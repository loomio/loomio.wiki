On a ubuntu 14.04 PC
in a directory called ca@A:/media/dat/loomio$:

        $ sudo apt-get update
        $ sudo apt-get install nodejs
        $ sudo apt-get install npm

        $ sudo apt-get install ruby
        $ sudo apt-get install postgresql postgresql-contrib
        $ sudo apt-get install rake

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
