How to get rid of ads on Spotify for Windows/Linux:  
  
Go to `C:\Windows\System32\drivers\etc\hosts`      (or /etc/hosts)
Right click on hosts, and press Open With... Notepad  
Then paste the following into the file:  
  
0.0.0.0 adeventtracker.spotify.com  
0.0.0.0 ads-akp.spotify.com  
0.0.0.0 audio-ak.spotify.com  
0.0.0.0 audio-akp.spotify.com  
0.0.0.0 spclient.wg.spotify.com  
0.0.0.0 analytics.spotify.com  
  
Then save the file. If it says failed try again, make sure you are saving as administrator.  
  
What this will do is redirect the subdomains where Spotify ads come from to the address 0.0.0.0 effectively removing them from your Spotify application.  
You will not be able to view your own profile or other people's profiles while this is active, but creating/deleting/editing playlists, searching for music, looking at artists, and listening to music/audiobooks/podcasts works normally.
