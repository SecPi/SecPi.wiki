# Configuration

## RabbitMQ

Configuration for RabbitMQ Server with SSL:

	[
	  {rabbit, [
	     {ssl_listeners, [5671]},
	     {ssl_options, [{cacertfile,"/certs/ca/cacert.pem"},
	                    {certfile,"/certs/server/manager.secpi.local.cert.pem"},
	                    {keyfile,"/certs/server/manager.secpi.local.key.pem"},
	                    {verify,verify_peer},
	                    {fail_if_no_peer_cert,false}]}
	   ]}
	].