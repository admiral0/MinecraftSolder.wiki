Minecraftsolder listens to localhost for security reasons. Here is an apache config to expose it to the internet

    Listen 8080
    
    <VirtualHost *:8080>
      DocumentRoot "/var/www/html"
      ServerName myhostname_or_omit-this-line.com
      ErrorLog "logs/mylogname"
      TransferLog "logs/myaccesslog"

      Alias /download "/path/to/soldercache"
      <Directory "/path/to/soldercache">
        Options -Indexes
        AllowOverride none
        Require all granted
      </Directory>
     
      ProxyPass /download !
      ProxyPass "/" "http://localhost:8000/"

    </VirtualHost>
