# [DOCKER]
=========
# FIRST OF ALL CREATE A DIRECTORY
mkdir web
## #INSIDE THAT DIRECTORY MAKE TWO DIRECTORY
mkdir html conf

## #NOW  GO TO HTML DIRECTORY AND CREATE A SIMPLE HTML FILE
cd html/
vi index.html

[
<html>

<head>

        <h1> this is basic  Docker demo  </h1>

</head>
<body>

        <h2>  This Website for Docker webserver image creation using alpine.
              This website is maintained by abdul ansari </h1>
</body>
</html>

]
## #NOW GO TO CONF DIRECTORY AND  CREATE CONFIGURATION FILE
cd conf
vi lighttpd.conf

[
server.document-root = "/var/www/html"
server.port = 80
server.indexfiles = ("index.html")
mimetype.assign = (
  ".html" => "text/html",
  ".txt" => "text/plain",
  ".jpg" => "image/jpeg",
  ".png" => "image/png"
)
]

## #NOW EXIT FROM CONF DIRECTORY AND CREATE A DOCKERFILE 
vi Dockerfile

[
FROM alpine
RUN apk update && apk upgrade 
RUN apk add --update lighttpd
COPY ./conf/* /etc/lighttpd/
COPY ./html/* /var/www/html/
EXPOSE 80
CMD ["lighttpd","-D","-f","/etc/lighttpd/lighttpd.conf"]

]
## #NOW BUILD AN IMAGE FROM DOCKERFILE 

docker build -t alpineweb:1.0 .

## #AFTER BULDING CREATE A CONTAINER USING CREATED IMAGE

docker run -d --name alpineserver -p 8081:80 alpineweb:1.0

## #NOW COPY PUBLIC IP AND SEARCH IT ON BROWSER WITH ITS PORT NUMBER

http://public_ip:8081/
