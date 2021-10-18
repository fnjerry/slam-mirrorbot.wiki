![Heroku](https://camo.githubusercontent.com/47b74ff276b477490b88911e98b0f9e272eada30dd3d78041cc966fba4f7315b/68747470733a2f2f74656c656772612e70682f66696c652f3930396161306366633633313963653535383061612e6a7067)

## Pre-requisites
* [Token Pickle](https://github.com/fnjerry/slam-mirrorbot#getting-google-oauth-api-credential-file) 
* [Github](https://github.com/fnjerry/slam-mirrorbot/wiki)account
* [Heroku](https://github.com/fnjerry/slam-mirrorbot/wiki) account
   
   >Recommended to use 1 App in 1 Heroku account  
   >Don't use bin/fake credits card, because your Heroku account will get banned  
   >Heroku is free service, so don't expect too much  
* Text editor
## Deployment
1. Star and Fork [repo then](https://github.com/fnjerry/slam-mirrorbot) then upload **token.pickle** to your forks, or you can upload your **token.pickle** to your Index and put your **token.pickle** link to `TOKEN_PICKLE_URL` (Recommended) (**NOTE**: If you don't upload **token.pickle** uploading will not work).  
2. Go to Repository `Settings` -> `Secrets`
![Settings]
(https://camo.githubusercontent.com/c07cdcc1717a519b3425ce45cae2c9e5155201de51b4544772f32491933c9fa7/68747470733a2f2f74656c656772612e70682f66696c652f6262386362306563656435636161643638613431622e6a7067)
3. Add the below Required Variables one by one by clicking `New Repository Secret` everytime.  
* `HEROKU_EMAIL`: Heroku Account Email Id in which the above app will be deployed  

* `HEROKU_API_KEY`: Your Heroku API key, get it from [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)  

* `HEROKU_APP_NAME`: Your Heroku app name, Name Must be unique  

* `CONFIG_FILE_URL`: Fill [this](https://raw.githubusercontent.com/fnjerry/slam-mirrorbot/master/config_sample.env) in any text editor. Remove the `_____REMOVE_THIS_LINE_____=True` line and fill the variables. For details about config you can see [Here](https://github.com/fnjerry/slam-mirrorbot#setting-up-config-file). Go to [https://gist.github.com/](https://gist.github.com/) and paste your config data. Rename the file to `config.env `then create secret gist. Click on Raw, copy the link. This will be your `CONFIG_FILE_URL`. Refer to below images for clarity.  
![123](https://camo.githubusercontent.com/7f0eeb25b4e5d1a4854b2962cff04a430702c9352cc89fb46a75aa692cda0846/68747470733a2f2f74656c656772612e70682f66696c652f3164386665633136353136613837626139643161632e6a7067)
![4](https://camo.githubusercontent.com/3ff622c77aa5ccfc7ed4d50da534bb491981d484b364b1b42fcbb43a81e2522b/68747470733a2f2f74656c656772612e70682f66696c652f3134393166393938333663643639346561313139352e6a7067)
![5](https://camo.githubusercontent.com/af6ba87d34f52af876e843f496718801bd94f37a6a662063b34f13875a89c778/68747470733a2f2f74656c656772612e70682f66696c652f3431366135353066376465643537396236333237322e6a7067)
* NOTE: Remove commit id from raw link to be able to change variables without updating the CONFIG_FILE_URL in secrets. should be in this form: https://gist.githubusercontent.com/username/gist-id/raw/config.env
* Before: https://gist.githubusercontent.com/anasty17/8cce4a4b4e7f4ea47e948b2d058e52ac/raw/19ba5ab5eb43016422193319f28bc3c7dfb60f25/config.env
* After: https://gist.githubusercontent.com/anasty17/8cce4a4b4e7f4ea47e948b2d058e52ac/raw/config.env
* You only need to restart your bot after editing `config.env` Gist secret.  
4. After adding all the above Required Variables go to Github Actions tab in your repo  

5. Select `Manually Deploy to Heroku` workflow as shown below:  
![manually deploy to heroku](https://camo.githubusercontent.com/c44060709fdc310fa3cf8fdbd0208a4f06b78467e77af3f22afb7c46c1828bad/68747470733a2f2f74656c656772612e70682f66696c652f3338666664613031363564393637316631643564632e6a7067)
6. Then click on Run workflow
![then click on run workflow](https://camo.githubusercontent.com/9d45421d688fb825728c23a73630178975984e3154446e45d0e14f6576bc3c13/68747470733a2f2f74656c656772612e70682f66696c652f6335623463326530326635383563623539666535632e6a7067)
7. `Done`! your bot will be deployed now.
## NOTE
* Don't change/edit variables from Heroku if you want to change/edit do it in `config.env` from your gist, after it just restart your Heroku app.
## Credits
* [AkhileshNS](https://github.com/AkhileshNS) for Github Workflow method to deploy Heroku app