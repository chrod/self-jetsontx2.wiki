Self can connect to a number of cloud services, and relies on these for interaction, using speech processing and conversational API's.  Visit the IBM Cloud Catalog, create an IBM ID, and log in to register your services.

[Create](https://developer.ibm.com/sso/bmregistration?lang=en_US&ca=dw-_-apiconnect-_-1-_-course) or [Log In](https://www-947.ibm.com/account/userservices/jsp/login.jsp?persistPage=true&page=/FIM2/sps/auth%3FFedName%3DIBM_WWW2_SAML20_EXTERNAL%26FedId%3Duuid701ae4b7-0145-1247-9531-cc6b0728b53f&PD-REFERER=https://developer.ibm.com/sso/bmregistration%3Flang%3Den_US%26ca%3Ddw-_-apiconnect-_-1-_-course&error=) to your IBM Cloud account using your IBM ID.

In all cases, you can register each service on a free or "lite" plan without service charges, to explore Self. 
To create each service, visit the [IBM Watson Cloud Catalog](https://console.bluemix.net/catalog), find the service you wish to enable (or use the links below), assign the service a unique name, and click "Create".  

![watson-services-list](https://www.ibm.com/developerworks/library/cc-watson-chatbot-conversation-nlu/image006.png)

**Required Services**
Self requires the following cloud services for verbal user interaction:
* [Conversation](https://console.bluemix.net/catalog/services/conversation)
* [Language Translator](https://console.bluemix.net/catalog/services/language-translator)
* [Speech to Text](https://console.bluemix.net/catalog/services/speech-to-text)
* [Text to speech](https://console.bluemix.net/catalog/services/text-to-speech)
* [Tone Analyzer](https://console.bluemix.net/catalog/services/tone-analyzer)

**Optional Services**
The following services are optional, for weather queries, visual recognition, etc:
* [Weather Company Data](https://console.bluemix.net/catalog/services/weather-company-data)	
* [Natural Language Classifier](https://console.bluemix.net/catalog/services/natural-language-classifier)	
* [Natural Language Understanding](https://console.bluemix.net/catalog/services/natural-language-understanding)
* [Language Translator](https://console.bluemix.net/catalog/services/language-translator)
* [Visual Recognition](https://console.bluemix.net/catalog/services/visual-recognition)
* [Personality Insights](https://console.bluemix.net/catalog/services/personality-insights)

To obtain username and password credentials for Self, click on a service's name and select "View Credentials".  An example of a set of creds for the Conversation service:

    {
      "url": "https://gateway.watsonplatform.net/conversation/api",
      "username": "xx1xx1xxx-1x1x-1x1x-1x1x-1x1x1xx1x1",
      "password": "xxxxxxxxxx"
    }

Copy username and password values for each service, and retain them for configuring Self.

After you've created all your services and obtained credentials, return to Self setup [Getting Started](https://github.com/chrod/self-jetsontx2/wiki/Getting-Started) wiki page to configure and run.