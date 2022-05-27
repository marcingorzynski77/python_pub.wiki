__engine = None
    __database_uri: str = ""

    def __new__(cls, internal_storage: str):
        if cls.__engine is None:
            cls.__database_uri = "sqlite:///{0}".format(internal_storage)
            engine_opts = {'poolclass': NullPool}
            cls.__engine = db.create_engine(SqlModel.__database_uri, engine_opts)
            db_session = sessionmaker(bind=cls.__engine)
            cls.__sc_session = scoped_session(db_session)
        return object.__new__(cls)

    @classmethod
    def reset_storage(cls, app):
        logging.info('Resetting sql storage: %s', cls.__database_uri)
        app.config['SQLALCHEMY_DATABASE_URI'] = cls.__database_uri
        app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
        db.init_app(app)
        db.app = app
        db.drop_all()
        db.create_all()

    @classmethod
    def __create_session(cls):
        # db_session = sessionmaker(bind=cls.__engine)
        # sc_session = scoped_session(db_session)
        # A db_session() instance establishes all conversations with the database
        # and represents a "staging zone" for all the objects loaded into the
        # database session object. Any change made against the objects in the
        # session won't be persisted into the database until you call
        # session.commit(). If you're not happy about the changes, you can
        # revert all of them back to the last commit by calling
        # session.rollback()
        return cls.__sc_session()

    @event.listens_for(Engine, "connect")
    def set_sqlite_pragma(dbapi_connection, connection_record):
        cursor = dbapi_connection.cursor()
        # www.sqlite.org/pragma.html
        cursor.execute("PRAGMA journal_mode=WAL")
        cursor.close()