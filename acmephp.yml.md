contact_email: acme@trustocean.com

defaults:
  distinguished_name:
      country: CN
      locality: Nanjing
      organization_name: Me Studio
  solver: http

certificates:
  - domain: www.domain.com
    distinguished_name:
      organization_name: Stark Industries
    subject_alternative_names:
      - www.domain2.com
      - www.domain3.com
    solver:
      name: http-file
      adapter: sftp
      root: /Project/nginx/www.domain.com/public
      host: server_ip
      username: root
      privateKey: /Users/xxx/.ssh/id_rsa