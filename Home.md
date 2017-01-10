Hosts 설정


* 127.0.0.1	www.adc.com
* 127.0.0.1	api.adc.com
* 127.0.0.1	sso.adc.com
* 127.0.0.1	file.adc.com


curl foo:bar@localhost:9000/oauth/token -d grant_type=password -d client_id=foo -d scope=read -d username=admin -d password=1111 -v 