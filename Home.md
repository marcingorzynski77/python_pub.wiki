 def test_inflation_swap_trade(self):
        print(f'*** Running {self.id()} ***')

        import trade.data_domain as data_domain
        data_domain.shared_data = self.shared_data

        from trade.messaging.event_sink import EventSink
        from trade.messaging import const
        from common.messaging.model.event import Event
        from common.messaging.model.control import Control

        bus_date = dt.date(2012, 3, 3)
        file_path = os.path.join(os.path.dirname(__file__), 'test_files', 'TradeExtract_Trade_RECON_MUST.csv')

        mq_producer = MagicMock()
        actor_ref = EventSink.start(mq_producer)
        try:

            event = Event(const.GATEWAY_SUMMIT_TRADE_RECON_MUST_FILE_AVAILABLE, bus_date,
                          source=self.config.service_name, event_payload=file_path)
            actor_ref.ask({'type': MessageType.event, 'message': event}, timeout=3)

            calls = [call(Event(event_name=const.GATEWAY_SUMMIT_TRADE_RECON_MUST_FILE_LOADED,
                                bus_date=bus_date,
                                source=self.config.service_name,
                                event_payload=file_path)),
                     call(Event(event_name=const.GATEWAY_SUMMIT_TRADE_RECON_MUST_DATA_AVAILABLE,
                                bus_date=bus_date,
                                source=self.config.service_name))]
            mq_producer.send_event.assert_has_calls(calls)

            calls = [call(Control(category=const.GATEWAY_SUMMIT_TRADE_RECON_MUST_FILE_ROW_COUNT,
                                  bus_date=bus_date,
                                  correlated_message_id=event.message_id,
                                  payload={"total": 326},
                                  source=self.config.service_name)),
                     call(Control(category=const.GATEWAY_SUMMIT_TRADE_RECON_MUST_DATA_ROW_COUNT,
                                  bus_date=bus_date,
                                  correlated_message_id=event.message_id,
                                  payload={"total": 326},
                                  source=self.config.service_name))]
            mq_producer.send_control.assert_has_calls(calls)

        finally:
            actor_ref.stop()

        from common.model.trade.inflation_swap import InflationSwap
        from trade.data_domain import ProductPartitionDataCache

        # build full cache
        data_domain.shared_data.build_cache(bus_date)
        trades = data_domain.shared_data.get_data(bus_date)
        self.assertEquals(len(trades), 326)

        key = ProductPartitionDataCache.build_cache_key(bus_date, ProductType.inflation_swap)
        trades_by_key = data_domain.shared_data.get_data_by_partition_key(bus_date, key)
        self.assertEquals(len(trades_by_key), 4)

        for record in trades_by_key:
            result = record.schema.dump(record)
            item = record.schema.load(result.data)
            self.assertTrue(isinstance(item.data, InflationSwap))

        key = ProductPartitionDataCache.build_cache_key(bus_date, ProductType.none)
        trades_by_key = data_domain.shared_data.get_data_by_partition_key(bus_date, key)
        self.assertEquals(len(trades_by_key), 1)