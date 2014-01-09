This guide is for non-developers who wish to deploy OSCurrency. Specifically, it's aimed at Local Exchange Operators (LXOs).

# Prerequisites:

* GitHub account: [signup here](https://github.com/join)
* Heroku account: [signup here](https://id.heroku.com/signup)
* Amazon Web Services account: [signup here](http://aws.amazon.com/)

# Step 1: Get the Code

The first thing you need is a copy of the OSCurrency source code. Go to https://github.com/oscurrency/oscurrency and click the 'Clone in Desktop' button in the right-hand sidebar.

![](https://draftin.com:443/images/4642?token=8iHESdY4Xzs3vgzRcQQUEqNxJ0--NTd2eN5z0TBkj_2zUsVgqKaS3HEVDvXTogGEvvWNbvN0tXlp4PuoSJkVPfY)

If you haven't used GitHub before, you'll be prompted to download and install the GitHub desktop app. It's available for Windows and Mac. Run it once once it's installed to sign in then go back to the OSCurrency GitHub page and click the 'Clone in Desktop' button again. Follow the instructions and this will download a copy of the code to your local machine.

**Note: Remember the folder you install the code into. You'll need it later.**

# Step 2: Set up Heroku

Heroku requires you to add an SSH key to your account in order to deploy applications. To do this, open your Heroku account settings page (https://dashboard.heroku.com/account) and scroll down to the section titled 'SSH Keys'.

![](https://draftin.com:443/images/4649?token=l_vT13FBM50aU_rRAPgRmS7ssFqnbklyBCYuGOIQTz9467V3K3Lip-hwqe9FXealXLDBTxBb6BeYao4UsnMJUYk)

When you installed GitHub it generated some SSH keys for you. Find your `.ssh` folder (it should be in your user's home folder) and open `github_rsa.pub`. Copy the contents and paste it into the `Add new SSH key` field on the Heroku page. Click 'Add Key' and your key will be uploaded.

**NOTE: There are two files associated with your key. `github_rsa` and `github_rsa.pub`. The first is your private key and should not be shared with anyone. The second is your public key and can be shared with anyone that asks for it.**

# Step 3: Configure and Deploy OSCurrency

OSCurrency comes with a deployment script to help you get it up and running. It does the following:

1. Creates an app on Heroku which will run the code
1. Creates an Amazon S3 bucket for storing files
1. Adds mail server credentials or sets up a free mailing account with SendGrid
1. Deploys the OSCurrency code to the Heroku app
1. Performs first-time setup on Heroku

If you like, you can save your credentials in `config/config.yml` so that you don't have to enter them every time.

Open the terminal (command prompt) and navigate to the OSCurrency folder you noted earlier when downloading the code using the GitHub app. Type `rake heroku:install` and hit enter to get things rolling.

If you haven't added them to the config file, you'll be asked for your Heroku API key, and then your Amazon credentials. The Amazon details will be  used to create the bucket for image uploads and also uploaded to Heroku for future use. Your Heroku API key (accessible at https://dashboard.heroku.com/account) is used to create and configure the app for the first time.

Optionally, you can also provide SMTP server credentials. If you leave these blank, a free account with SendGrid will be created to handle email for you.