I'm using Raspbmc that uses Dropbear ssh server instead of openssh.

## solution found...

I finnaly found where was the problem and I finally patcher go.crypto/ssh package. 

The solution is explained in the issue And an issue:
https://code.google.com/p/go/issues/detail?id=8657 with a patch.


## what appends
Dropbear is tiny and is perfect for a raspberry-pi to not overload system. That's ok for me.

But, as explained in the homepage of the project, tunneling seems to be bogus. I really don't know if the problem comes from go package (go.crypto/ssh) or dropbear.

With openssh-server installed on raspbmc, the tunnel is working without any problem. 

This is what I tried:

I changed dropbear port to 2222 and installed openssh-server. After restart of my raspberry, restarted dropbear server 

    $ sudo service dropbear restart

So now, there is 2 ports open:

* 22 -> openssh
* 2222 -> dropbear

## First try, open tunnel with ssh command

On my computer, I open a simple socket where I can send some data

    echo "hello...\n" | nc -l 8088 

And then I open ssh tunnel on Dropbear (from my desktop)

    $ ssh -N -R :8080:127.0.0.1:8088 pi@raspbmc.local -p 2222

On raspberry:

    $ nc 127.0.0.1 8088

Seems to be ok.

## Then... GO program

Now, tried this code:

```go
package main

import (
	"code.google.com/p/go.crypto/ssh"
	"fmt"
	"log"
)

const (
	PORT = "2222" // set it to 22 to test openssh
	ADDR = "192.168.1.50"
	USER = "pi"
	PASS = "raspberry"
)

func main() {
	config := &ssh.ClientConfig{
		User: USER,
		Auth: []ssh.AuthMethod{
			ssh.Password(PASS),
		},
	}
	// Dial your ssh server.
	conn, err := ssh.Dial("tcp", ADDR+":"+PORT, config)
	if err != nil {
		log.Fatalf("unable to connect: %s", err)
	}
	defer conn.Close()

	// Request the remote side to open port 8080 on all interfaces.
	l, err := conn.Listen("tcp", "127.0.0.1:8080")
	if err != nil {
		log.Fatalf("unable to register tcp forward: %v", err)
	}
	defer l.Close()

	con, _ := l.Accept()
	b := make([]byte, 512)
	con.Read(b)
	fmt.Println(b)
}

```

Run this:

    $ go run main.go

On raspberry:

    echo "hello" | nc 127.0.0.1 8080

On computer, nothing appears

Change PORT const to 22 and rerun main.go. Now, message is sent.

So I really guess that the problem comes from crypto package for the Accept() function. 

See more...
===========

I opened discussion on go-nuts
https://groups.google.com/forum/#!topic/golang-nuts/k6V8AbBgc1k

And an issue:
https://code.google.com/p/go/issues/detail?id=8657