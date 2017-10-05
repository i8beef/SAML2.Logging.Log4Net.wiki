To use this library with SAML2, just add the following element to the _SAML20Federation_ section of the Web.config:


    <saml2>
        ...
        <logging loggingFactory="SAML2.Logging.Log4Net.Log4NetLoggerFactory, SAML2.Logging.Log4Net" />
    </saml2>
