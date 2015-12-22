# Configuration

## RabbitMQ

Configuration for RabbitMQ Server with SSL.
Edit `/etc/rabbitmq/rabbitmq.config`:

	[
	  {rabbit, [
	     {ssl_listeners, [5671]},
	     {ssl_options, [{cacertfile,"/certs/ca/cacert.pem"},
	                    {certfile,"/certs/server/server.secpi.local.cert.pem"},
	                    {keyfile,"/certs/server/server.secpi.local.key.pem"},
	                    {verify,verify_peer},
	                    {fail_if_no_peer_cert,false}]}
	   ]}
	].

Add User:
```
rabbitmqctl add_user secpi <password>
rabbitmqctl set_permissions secpi ".*" ".*" ".*"
```

Enable Web Admin:
```
rabbitmq-plugins enable rabbitmq_management
```

Make secpi user admin:
```
rabbitmqctl set_user_tags secpi administrator
```

Create and move certificates: e.g. /etc/rabbitmq/ssl.  
Make sure your SD card has at least 8 GB of memory. (needed for rabbitmq)