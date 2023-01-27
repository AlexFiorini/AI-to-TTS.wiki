Welcome to the AI-to-TTS wiki!
## Prerequisites:
### OpenAI
In order to execute this program you need an OpenAI account and you need a Key.  
1. Firstly, create an account for free at https://openai.com/api/login/.  
2. Then you need to create a key for your account at https://beta.openai.com/account/api-keys.  
- Click on "Generate new secret key"
![](https://raw.githubusercontent.com/AlexFiorini/AI-to-TTS/main/Images/Generate-key.png)
- Click on the copy icon and paste it into OpenAI.json into OPENAI_API_KEY or you can set it as an environment variable with the same name.
![](https://raw.githubusercontent.com/AlexFiorini/AI-to-TTS/main/Images/Key-generated.png)

## Install the requisites:

``` bat
pip install -r requirements.txt
```

## Run the software:

``` bat
py __main__.py
```