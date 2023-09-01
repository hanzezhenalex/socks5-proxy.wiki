# Arch
The arch is simple since the program is in a very beginning stage.<br>
Major components are listed in the following chart.
<br>
![proxy](https://github.com/hanzezhenalex/socks5-proxy/assets/131222191/8b4411c1-92ce-4819-9b86-e56bfe84ba35)
<br>
### TcpServer
`TcpServer` provides a basic function for handling tcp connection. It creates a `Context` when there is a new connection and runs the `TcpHandler`s in sequence. If you are familiar with Gin, you will find that the processing is very similar.<br>
### Process of socks5 protocol
The process of socks5 protocol is wrapped as handlers and set to TcpServer according to the need. `Piper` is used in the final handler, transferring the data from one connection to another. Pay attention when closing.
### ConnMngr
Connection manager as ConnMngr decides whether we can forward the data for the connection. ConnMngr provides `Dialer` to create a new connection and a `TcpHandler` for piping, control operations will be injected. Different implementation has different abilities.
* `ConnAccessMngr` controls whether the user could access the target addr. 
* `ConnQuotaMngr` performs quota management.
Be careful for performance.

# Local Mode
In this mode, the server directly proxies the socks requests.<br>
<img src="https://github.com/hanzezhenalex/socks5-proxy/assets/131222191/4dc94a39-6a50-4fa5-b291-66f4b7a5a74b" width=600px height=500px><br>
To process protocol itself, we set all the protocol related handlers to the TcpServer.
``` go
//
func registerMiddlewares(s *src.TcpServer, local bool, dialer src.Dialer) {
	if local {
		logrus.Info("running in local mode")
		s.Use(
			protocol.AuthMethodNegotiation([]byte{protocol.NoAuthenticationRequired}),
			protocol.Auth(),
			protocol.CommandNegotiation([]byte{protocol.Connect}),
			protocol.Command(dialer),
		)
	} else {
		logrus.Info("running in remote mode")
		s.Use(
			protocol.ServerSayHello(),
			protocol.CommandNegotiation([]byte{protocol.Connect}),
			protocol.Command(dialer),
		)
	}
}
```