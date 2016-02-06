On a ubuntu 14.04 PC
in a directory called ca@A:/media/dat/loomio$:

        $ sudo apt-get update
        $ sudo apt-get install nodejs
        $ sudo apt-get install npm

        $ sudo apt-get install ruby
        $ sudo apt-get install postgresql postgresql-contrib


(it means, for instance, that the last command is ca@A:/media/dat/loomio$ sudo apt-get install rake
on ubuntu bash).

Then I clone the repository: 
`ca@A:/media/dat/loomio$ git clone https://github.com/loomio/loomio.git
Clonar en «loomio»...`

and launch the rake process: 

`ca@A:/media/dat/loomio/loomio$ rake bootstrap`
`rake aborted!`
`cannot load such file -- bundler/setup`
`/media/dat/loomio/loomio/config/boot.rb:6:in `<top (required)>'`
`/media/dat/loomio/loomio/config/application.rb:1:in `<top (required)>'`
`/media/dat/loomio/loomio/Rakefile:5:in `<top (required)>'`
`(See full trace by running task with --trace)`

something was wrong :(


So I added 

        $ sudo apt-get install rake 
        $ sudo apt-get install libmagickwand-dev
ca@A:/media/dat/loomio$ cd loomio/
ca@A:/media/dat/loomio/loomio$ sudo apt-get install bundler


ca@A:/media/dat/loomio/loomio$ rake bootstrap
Your Ruby version is 1.9.3, but your Gemfile specified 2.3.0

$ sudo apt-add-repository ppa:brightbox/ruby-ng
$ sudo apt-get update
Install the package:
`$ sudo apt-get install ruby2.3 ruby2.3-dev`

`ca@A:/media/dat/loomio/loomio$ ruby2.3 -v`
`ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-linux-gnu]`


`ca@A:/media/dat/loomio/loomio$ sudo gem install nokogiri -v '1.6.6.2'`
`ca@A:/media/dat/loomio/loomio$ **sudo** bundle install`

(it will take several minuts)


Follow as specificated here
https://docs.omniref.com/github/loomio/loomio/1.4.0




