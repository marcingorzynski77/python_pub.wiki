import datetime as dt
import logging
import uuid
from common.messaging.model.event import Event
from common.util.dateutil import local_from_utc
from notification.config import config
from notification.message_builder import MessageBuilder
from notification.data_domain import get_events
from notification.messages import const

log = logging.getLogger(__name__)


class OepToolFailure(MessageBuilder):

    def __init__(self, event: Event):
        logging.info('Running OepToolFailure message')
        super(OepToolFailure, self).__init__(config.oep_tool_failure, 'oep_tool_info/oep_tool_failure.jinja2',
                                             event.bus_date)

        self.run_id: uuid = event.run_id
        self.failure_time: dt.datetime = local_from_utc(event.time_created)
        self.description: str = event.event_payload
        self.start_time: dt.datetime = None
        self.calculation_type: str = None
        self.config: {} = config.oep_tool_finish
        self.__get_start_info()

    def __get_start_info(self):
        events = get_events(self.bus_date, const.SERVICE_OEP_CALCULATION_START)
        start_event: Event = None
        for event in events:
            if event.run_id == self.run_id:
                start_event = event
                break

        if start_event is not None:
            self.start_time = local_from_utc(start_event.time_created)
            self.calculation_type: str = start_event.event_payload
