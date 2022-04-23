import os
import logging
import pandas as pd
from common.storage.file_api import FileApi
from common.cache.domain import DataDomainBase
from common.config import config, Configuration
from common.util.state import State
from common.storage.payload_readers import PayloadReader
from ..model.event import Event
from ..model.control import Control
from ..producer import Producer
from .gateway_event_sink import GatewayEventSinkActor

logging = logging.getLogger(__name__)


class FileGatewayEventSinkActor(GatewayEventSinkActor):
    """ handler for all global event messages on the service bus """

    def __init__(self, mq_producer: Producer,
                 actor_config: Configuration,
                 data_domain: DataDomainBase,
                 payload_reader: PayloadReader):
        super(FileGatewayEventSinkActor, self).__init__(mq_producer, actor_config, data_domain)
        self.file_row_count_message = None
        self.file_api = FileApi(actor_config, payload_reader)

    def handler_data_insert(self, event: Event):
        State.busy(f"Processing {event.event_name}. Data insert.")
        logging.debug('Executing handler data insert')
        file_path = event.event_payload
        logging.info('File path: %s', file_path)
        self.file_api.insert(file_path, event.bus_date, event.event_name)

    # validation of a source - override in inherited classes if needed
    # noinspection PyMethodMayBeStatic
    def handler_source_validation(self, event: Event) -> (bool, str):
        file_path = event.event_payload
        if not os.path.exists(file_path):
            exception_msg = f'File {file_path} does not exist'
            logging.warning(exception_msg)
            return False, f'File {file_path} does not exist'
        return True, None

    # duplication check
    def handler_duplication_check(self, event: Event) -> (bool, str):
        State.busy(f"Processing {event.event_name}. Duplication check.")
        file_path = event.event_payload
        logging.info('Checking if file was already loaded: %s', file_path)

        stored_file_info = self.file_api.get_meta_data(event.bus_date, event.event_name)
        if stored_file_info:
            if 'file_path' in stored_file_info:
                stored_file_path = stored_file_info['file_path']
                if stored_file_path != file_path:
                    return False, f'File {file_path} already received and the file had been loaded'

            if 'modified_at' in stored_file_info:
                stored_modified_at = stored_file_info['modified_at']
                modified_at = os.path.getmtime(file_path)
                if stored_modified_at != modified_at:
                    return False, None

            if 'size' in stored_file_info:
                stored_size = stored_file_info['size']
                size = os.path.getsize(file_path)
                if stored_size != size:
                    return False, None

            return True, f'File {file_path} has already been received and loaded'
        else:
            return False, None

    # standard validation of the file import - override in inherited classes if needed
    def handler_data_validation(self, event: Event) -> (bool, str):
        State.busy(f"Processing {event.event_name}. Data validation.")
        file_path = event.event_payload
        count, exception_msg = self.data_domain.try_parsing_all_records(file_path)
        if count is None:
            return False, exception_msg
        else:
            self.mq_producer.send_control(Control(bus_date=event.bus_date,
                                                  correlated_message_id=event.message_id,
                                                  category=self.file_row_count_message,
                                                  payload={'total': count},
                                                  source=self.config.service_name))
            return True, ""

    # noinspection PyMethodMayBeStatic
    def set_success_failure_messages(self, event: Event):
        if event.event_name in self.interesting_events:
            self.success_event_message = event.event_name.replace('AVAILABLE', 'LOADED')
            self.failure_event_message = event.event_name.replace('AVAILABLE', 'FAILURE')
            self.file_row_count_message = event.event_name.replace('AVAILABLE', 'ROW.COUNT')
            self.ignored_event_message = event.event_name.replace('AVAILABLE', 'IGNORED')
        else:
            self.success_event_message = None
            self.failure_event_message = None
            self.file_row_count_message = None

    # noinspection PyMethodMayBeStatic
    def handler_pre_processing(self, event: Event):
        pass

    # noinspection PyMethodMayBeStatic
    def handler_post_processing(self, event: Event):
        self.send_data_available_message = True

    # standard gateway data control handler
    def handler_data_available_control(self, event: Event):
        State.busy(f"Processing {event.event_name}. Data availability control.")
        res = self.data_domain.get_data(event.bus_date)
        if isinstance(res, pd.DataFrame):
            count = res.shape[0]
        else:
            count = len(res)

        self.mq_producer.send_control(Control(bus_date=event.bus_date,
                                              correlated_message_id=event.message_id,
                                              category=self.data_row_count_message,
                                              payload={'total': count},
                                              source=self.config.service_name))

