import datetime as dt
import logging
import os
import sys
import smtplib
from abc import ABC
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from jinja2 import Template, Environment, FileSystemLoader
from notification.config import config as service_config


logging = logging.getLogger(__name__)


class MessageBuilder(ABC):
    recipient: str = None
    recipient_cc: str = None
    title: str = None
    template: Template = None
    bus_date: dt.date = None
    config: {} = None

    def __init__(self, msg_config: {}, template_file: str, bus_date: dt.date):
        if not msg_config:
            pass
        self.config = msg_config
        self.bus_date = bus_date

        if 'title' in self.config:
            self.title = self.config['title']
            logging.info('Config: Title: %s', self.title)
        else:
            logging.error('Missing "title" entry in the configuration')

        if 'recipient' in self.config:
            self.recipient = self.config['recipient']
            logging.info('Config: Recipient: %s', self.recipient)
        else:
            logging.error('Missing "recipient" entry in the configuration')

        if 'recipient-cc' in self.config:
            self.recipient_cc = self.config['recipient-cc']
            logging.info('Config: Recipient CC: %s', self.recipient_cc)

        self.generated_on: str = dt.datetime.now().strftime("%d %B %Y")
        self.generated_at: str = dt.datetime.now().strftime("%H:%M:%S")

        if getattr(sys, 'frozen', False):
            # noinspection PyUnresolvedReferences
            root_folder = sys._MEIPASS  # path when running from exe built by pyinstaller
        else:
            root_folder = os.path.dirname(sys.modules['__main__'].__file__)
        templates_full_path = os.path.join(root_folder, 'templates')
        logging.info('Templates full path: %s', templates_full_path)

        jinja_env = Environment(loader=FileSystemLoader(templates_full_path))
        jinja_env.filters["number"] = self._format_number
        jinja_env.filters["timestamp"] = self._format_timestamp
        jinja_env.filters["part"] = self._format_part
        jinja_env.filters["percent"] = self._format_percent

        logging.info('Templates: %s', jinja_env.list_templates())
        self.template = jinja_env.get_template(template_file)

        if service_config.environment_tag:
            self.title = f'{self.title} {service_config.environment_tag} COB {self.bus_date:%Y-%m-%d}'
        else:
            self.title = f'{self.title} COB {self.bus_date:%Y-%m-%d}'

    def __generate_body(self):
        if self.template is not None:
            rendered_content = self.template.render(message=self)
            if not rendered_content:
                logging.warning("Render returned None!")
                return None
            return rendered_content

    @staticmethod
    def _format_number(value):
        if value is None:
            return "N/A"
        if isinstance(value, int):
            return f"{value:,}"
        if isinstance(value, str):
            if value.isdigit():
                return f"{value:,}"
        return "N/A"

    @staticmethod
    def _format_percent(value):
        if value is None:
            return "N/A"
        if isinstance(value, float):
            return f"{value:.0%}"
        if isinstance(value, str):
            if value.isdigit():
                return f"{value:.0%}"
        return "N/A"

    @staticmethod
    def _format_timestamp(value):
        if value is None:
            return "N/A"
        if isinstance(value, dt.date):
            return value.strftime('%Y-%m-%d %H:%M:%S')
        return "N/A"

    @staticmethod
    def _format_part(value, part_number):
        if value:
            value_parts = value.split("|")
            if len(value_parts) > part_number:
                return value_parts[part_number]
            else:
                return value_parts[len(value_parts)-1]
        else:
            return "N/A"

    def send(self, bus_date: dt.date):
        body = self.__generate_body()
        if body is None:
            return

        msg = MIMEMultipart('alternative')
        msg['Subject'] = self.title
        msg['From'] = service_config.sender
        msg['To'] = self.recipient
        if self.recipient_cc is not None:
            msg['Cc'] = self.recipient_cc

        # Attach parts into message container.
        msg.attach(MIMEText(body, 'html'))

        logging.debug(msg.as_string())
        file = open("last_message.html", "w")
        file.write(body)
        file.close()

        logging.info('Sent %s email to %s', msg['Subject'], self.recipient)

        # Send the message via SMTP server.
        if service_config.smtp and service_config.port:
            smtp = smtplib.SMTP(service_config.smtp, service_config.port)
            smtp.send_message(msg)
            smtp.quit()
