# AWS AI Services App Inventor Extension Wiki

AWS AI Services App Inventor Extension is a [App Inventor](http://ai2.appinventor.mit.edu) [Extension](http://ai2.appinventor.mit.edu/reference/other/extensions.html) that allows users to try [Amazon Web Services](https://aws.amazon.com/) AI Services like [Amazon Polly](https://aws.amazon.com/polly/), [Amazon Translate](https://aws.amazon.com/translate/) and [Amazon Rekognition](https://aws.amazon.com/rekognition/) for converting text to speech, translating text between different languages and object and text detection in images.

Try extension with sample app called Fruit Detector [here](https://ceyhunozgun.github.io/awsAIServicesAppInventorExtension/FruidDetector.aia). The app detects the fruit from the picture taken, translates its name to another language and says the translated name. You can try the app in App Inventor 2, [Thunkable](http://thunkable.com), [AppyBuilder](https://appybuilder.com/), [Kodular](https://www.kodular.io/), [DroidMaker](https://www.droidmaker.io/), [Hybro Studio](https://hybrostud.io).

You can download the extension [here](https://ceyhunozgun.github.io/awsAIServicesAppInventorExtension/tr.com.ceyhunozgun.appinventor.aws.aix).

For more information, see my blog post [here]().

# Blocks

The extension includes blocks for Amazon Polly, Amazon Translate and Amazon Rekognition.
All extension components have 2 common methods.

![Common blocks for the extension](https://ceyhunozgun.github.io/awsAIServicesAppInventorExtension/blocksCommon.png)

This two blocks are used for showing and deleting the stored AWS credentials.

When the blocks is used first time the extension asks for AWS Access Key Id, AWS Secret Key and [AWS region](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.RegionsAndAvailabilityZones.html).
Enter your AWS Access Key Id and Secret Access Key. For more information on getting access keys, see [here](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys).
Please note that you **should keep your AWS secret keys private**, and I recommend you to apply 'Least Privileges' practice for these credentials. For more information, see [**IAM Best Practices**](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html). 

## Amazon Polly Blocks
![Blocks for Amazon Polly](https://ceyhunozgun.github.io/awsAIServicesAppInventorExtension/blocksPolly.png)

### choose language [language]
Selects the language that will be used by Amazon Polly. Currently supported languages are English, Spanish, French, German, Italian and Turkish.

### Method Synthesize [text]
Converts text to speech using Amazon Polly **[SynthesizeSpeech](https://docs.aws.amazon.com/polly/latest/dg/API_SynthesizeSpeech.html)** method in selected language. When method returns **AudioIsReady** event is generated. If method is succeeds the path of audio file is returned in the **audio** variable. You can use the audio to set the **Source** property of **Player** component to play the audio.

### Property Language
The language that will be used for speech.Currently supported values are en for English, es for Spanish, fr for French, de for German, it for Italian and tr for Turkish.

## Amazon Translate Blocks

### choose source language [language]
Selects the language that will be used as source language by Amazon Translate. Currently supported languages are: Currently supported languages are English, Spanish, French, German, Italian and Turkish. Please note that Amazon Translate supports the translation from English to other languages and from other languages to English only for now.

### choose target language [language]
Selects the language that will be used as the target language by Amazon Translate. 

### translate [text]
Translates the text from selected source language to selected target language using Amazon Translate [translateText](https://docs.aws.amazon.com/translate/latest/dg/API_TranslateText.html) method and sets translatedText variable.

### translatedText
Contains the translation result.

