# Introduction

This is a simple chat program via WifiDirect(P2P) on Android.

# Usage

1:push [scan] button to scan peers on WifiDirect(P2P).  
2:select one peer from listView to connect with it.  
3:When connection is established, screen ( fragment ) is changed.  
4:If your android becomes the server, then wait for connection from client.  
  If your android becomes the client, then push [Connect] button to connect  to the server.  
5:After connection between the server and the client is established, you can send characters in EditText　by pushing  [Send] button.  
  
# What I learned by making this program

1:change fragment via FragmentManager

2:get activity from fragment

3:get a little understand about the life cycle of Activity and Fragment, and the necessity of saving (restoring) variables using Bundle. However, I did not use Bundle in this program.

4:"gravity" setting of TextView

# Photos

![](https://github.com/cofwablade/WifiChat/blob/master/description/1.jpg)
![](https://github.com/cofwablade/WifiChat/blob/master/description/2.jpg)
![](https://github.com/cofwablade/WifiChat/blob/master/description/3.jpg)
![](https://github.com/cofwablade/WifiChat/blob/master/description/4.jpg)
![](https://github.com/cofwablade/WifiChat/blob/master/description/5.jpg)
