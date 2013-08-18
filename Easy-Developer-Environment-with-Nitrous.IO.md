Sign up at https://www.nitrous.io and create a free box.

Note the "Preview URI" - for instance https://oscurrency-demo-23892.usw1.actionbox.io: \<port\>

If you trust Nitrous.IO with your Github account, follow the instructions for adding a Nitrous SSH key to your Github account: http://help.nitrous.io/github-add-key/

Click the fork button at https://github.com/oscurrency/oscurrency to have your own fork at https://github.com/yourname/oscurrency

In you Nitrous Box's terminal:

$ git config --global user.email "yourname@example.com"
                                                             
$ git config --global user.name "yourname"

$ cd workspace

$ git clone https://github.com/yourname/oscurrency.git

$ cd oscurrency

$ bundle install

$ rake install

$ rails s


You're done!  Use the "Preview URI" but change \<port\> to 3000 and change https to http.