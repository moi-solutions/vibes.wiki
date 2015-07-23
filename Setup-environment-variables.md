You need a dropbox token. ([more...](https://github.com/moi-team/vibes/wiki/Get-Dropbox-Token))

Open file on edit mode

    vi /home/pi/.profile

Press **i** key to enter to edit mode. 

Go to the last line and paste this:

    export LOCAL_DIRECTORY='./files/'
    export DROPBOX_TOKEN='dropbox token here'

Now press **esc** key and type:

   :wq

* w = write
* q = quit
* wp = write and quit