# Deploy a shadow link

## Render
* Create a render account with smailpro or gmail
* Click on Static Sites 
<br><kbd><img src="https://i.ibb.co/rxNGf4D/image.png" width="250px" style="border-radius: 12px;"></img>
</kbd>

* scroll to the bottom and click "Public Git repository" 

<br><kbd><img src="https://i.ibb.co/TgjcC2H/image.png"></img></kbd><br>

* Paste this link https://github.com/Wyn213/shadower
* click "Continue"
* (you may need to set the "Publish Dir" to **./**

### add a freedns subdomain

* create a freedns account (temp emails get banned fast)
* create a subdomain with whatever domain and educational name
* make an A record pointing to **216.24.57.1**
* open your render static site
* click on "Settings"
* scroll down to "custom domain"
* click add custom domain and paste your domain in
* wait for the cert to be issued