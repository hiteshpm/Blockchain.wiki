## Prerequisites

1.Install cURL

--> Download from the link    (https://curl.haxx.se/download.html) or

--> in Ubuntu use following command to install cURL

     sudo apt install curl  (it will ask sudo root user password)

-->Once installed you can use it as follows to see the headers:

$ curl -I https://www.google.co.in/

output: it will show header as follows:

hitesh@hitesh-VirtualBox:~$ curl -I https://www.google.co.in/
HTTP/1.1 200 OK
Date: Mon, 05 Mar 2018 09:32:16 GMT
Expires: -1
Cache-Control: private, max-age=0
Content-Type: text/html; charset=ISO-8859-1
P3P: CP="This is not a P3P policy! See g.co/p3phelp for more info."
Server: gws
X-XSS-Protection: 1; mode=block
X-Frame-Options: SAMEORIGIN
Set-Cookie: 1P_JAR=2018-03-05-09; expires=Wed, 04-Apr-2018 09:32:16 GMT; path=/; domain=.google.co.in
Set-Cookie: NID=125=Wxq16SvU02cUn9HaNFUwNWqlhKWx1VDmZ8OCRIrU6DwWD-Ow1QRIZRpyZ0qToGo3KVu8gedevzB1_0kP2xf0_y3jpCP_Hn2zf8KNU7KYmZi5xT5jhCSDC54g10AFT9rw; expires=Tue, 04-Sep-2018 09:32:16 GMT; path=/; domain=.google.co.in; HttpOnly
Alt-Svc: hq=":443"; ma=2592000; quic=51303431; quic=51303339; quic=51303338; quic=51303337; quic=51303335,quic=":443"; ma=2592000; v="41,39,38,37,35"
Transfer-Encoding: chunked
Accept-Ranges: none
Vary: Accept-Encoding

2.Docker and Docker Compose

-->
