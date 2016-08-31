To use this library with SAML2, just add the following element to the _SAML20Federation_ section of the Web.config:


    <SAML20Federation>
        ...
        <Logging loggingFactory="SAML2.Logging.Log4Net.Log4NetLoggerFactory, SAML2.Logging.Log4Net" />
    </SAML20Federation>
