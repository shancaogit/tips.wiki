```
curl -v -X POST -H "Content-Type:application/fastinfoset" -H "Accept:application/fastinfoset" http://localhost:8080/search -D@tva_search_request.fi

curl -v -X POST -H "Content-Type:application/xml" -H "Accept:application/xml" http://localhost:8080/search -D@search.xml

curl -X POST -H 'username:XXXXX' -H 'password:XXXXXX' -H 'Content-Type:application/x-www-form-urlencoded' http://localhost:8080/oauth/token
```