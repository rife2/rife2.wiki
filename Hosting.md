A few people have asked me about recommendations for hosting RIFE2 and Java
web applications. I recommend getting any solution of a reputable company that
provides you full root access and unlimited data. If you find a cheap solution
that seems too good to be true, make sure to double-check how long the company
has been around for and if they seem trustworthy. If you can't find proof that
is comforting, assume it's not a good choice.

## Recommended hosting providers

There are many long-term reliable hosting providers with a good reputation out
there, for example:

* [A2 Hosting](https://www.a2hosting.com)
* [Amazon EC2](https://aws.amazon.com/ec2)
* [DigitalOcean](https://www.digitalocean.com)
* [DreamHost](https://www.dreamhost.com)
* [Hetzner](https://www.hetzner.com)
* [Hostinger](https://www.hostinger.com)
* [Liquid Web](https://www.liquidweb.com)

Any VPS or dedicated hosting packages at these providers will do the trick.

I have personally been using [Hetzner](https://www.hetzner.com) dedicated
servers for since 2012 and can vouch for their reliability, performance and
competitive pricing.

Recently, Hetzner has moved into the [cloud VPS](https://www.hetzner.com/cloud)
product offering, and their cheapest solution of $4/month is totally
adequate to start hosting your RIFE2 web application.

Time moves quickly in the hosting world, but today (01/01/2023) Hetzner's
solution has my preference. Below is a concise write-up with how you can get
from zero to a deployed SSL protected site running RIFE2. I'm taking a few
shortcuts, as it's not really recommended to run in production straight from
Gradle or [bld](https://rife2.com/bld). However, installing a dedicated servlet container and deploying war
files is currently out of scope of this document.

Let's get started!

## Step-by-step instructions on Hetzner's cloud

### Create a Hetzner cloud account

Go to https://console.hetzner.cloud and log into your account, or register to
create one.

### Create a new cloud server

* Pick your datacenter (us-east for me)
* Select the latest Ubuntu image
* Select the VPS type (cheapest is fine, unless you know you need more)
* Select to receive public IPv4 address
* Add your SSH key (strongly recommended for security and easy of use)
* Set up a firewall rule with the following open incoming ports:  
  `TCP 22`, `ICMP`, `TCP 80`, `TCP 443` and `TCP 8080` (8080 will be removed later)
* Any of the other options are up to you, but for a first try I would recommend
  you just start with the simplest one as an experiment and delete it later
* Create and Buy the VPS instance, it'll be ready in seconds

### Connect to your server with SSH

* Once your server is created, click on it in the cloud console
* At the top you'll see it's IP address, for instance `5.161.98.146`
* Open a terminal and type:
```console
ssh root@5.161.98.146
```
* If you set up your SSH keys correctly, you'll now be connected to your VPS's
  console

### Get your server ready for hosting

Type the following in the console:

```console
apt update
apt -y upgrade
apt -y install openjdk-17-jdk-headless nginx snapd
```

This will update all the packages your server knows about, install the Java JDK,
nginx that we'll use as a remote proxy and snapd that we'll use to install
certbot for a free SSL certificate.

### Create a new user account and start the server

It's always recommended to run any Java server activity in a separate user
account for security reasons.

Let's do that on the console:

```console
useradd -m -d /opt/jetty-base -s /bin/bash jetty
su - jetty
```

The last command changed the active user to being `jetty`.

Let's check out the RIFE2 sources and start the built-in examples:

```console
git clone https://github.com/rife2/rife2.git
cd rife2
git -c url."https://github.com/".insteadOf=git@github.com: submodule update --init
./bld compile-examples run-examples
```

The RIFE2 core is a git submodule with an SSH address. The `url` setting
fetches it over HTTPS instead, so that the server doesn't need a GitHub key.

Now open a web browser and point it to the IP address of your server and port
`8080`, for example: http://5.161.98.146:8080

You should see the index page of all RIFE2 examples and be able to click through
them to try them out.

You'll notice that your console is currently stalled and that you don't see the
regular prompt, that's because [bld](https://rife2.com/bld) is running the embedded RIFE2 server as
a foreground process. Press `ctrl+c` to stop the foreground process, and type in
the following to start the same thing in the background:

```console
nohup ./bld run-examples > build.log 2>&1 < /dev/null &
```

> **NOTE:** This is not the recommended way to run a production web server, but
> it will do for this example. Instead of running the web application with
> [bld](https://rife2.com/bld), you might want to look into installing Jetty 
> or Tomcat, and deploying the web application's war archive to that servlet
> container. Most servlet containers also default to port 8080, so all the other
> instructions here should apply.

### Configure nginx as a reverse proxy

Your web server is now running on port 8080, but you'll want your visitors to
be able to access your website without adding that port number. There are
several solutions to handle this, I tend to gravitate towards setting up a
reverse proxy that passes on the requests. This can for instance come in handy
later, if you have other web servers running on the same machine with other port
numbers.

Log out of the `jetty` user and go back to the `root` using by pressing `ctrl+d`.

Now edit the configuration of the nginx reverse proxy for jetty:

```console
nano /etc/nginx/sites-available/jetty
```

These should be its contents, you can copy/paste it:
```nginx
server {
    listen 80 default_server;
    server_name _;
    location / {
        proxy_pass http://localhost:8080;
        proxy_redirect off;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

> **NOTE:** When your configuration evolves, you might need to use name-based virtual
> hosts to pass the requests on to. If you then also use services like CloudFlare
> that proxy the requests for caching and change the DNS, you need to add your
> virtual hostname to your local machine's /etc/hosts file. Failing to do so will
> create an infinite request loop that could be really confusing to track down.

Press `ctrl+x` to exit the `nano` editor and press `y` to confirm that you want
to save your changes.

Now activate the site you created, remove the default site, and restart nginx:

```console
rm /etc/nginx/sites-enabled/default
ln -s /etc/nginx/sites-available/jetty  /etc/nginx/sites-enabled/jetty
service nginx restart
```

You can now visit the web application without the `8080` port added:
[http://5.161.98.146](http://5.161.98.146)

### Get a domain name and enable SSL

You really should not be running any public websites without using SSL.
In order to use the freely available [Let's Encrypt](https://letsencrypt.org)
service, you need to have a domain name available.

If you don't have a domain name, you can for instance get a free subdomain at
[No-IP](https://www.noip.com). Once you've created an account and a hostname at
No-IP, you can use the Dynamic DNS settings page of your No-IP account to fill
in the IP address of your VPS. No-IP also provides a tool that allows your IP to
be updated automatically, check their documentation if you're interested in
using that.

For this example, I've registered `rife2.hopto.org` at No-IP and pointed it to
the IP address `5.161.98.146`. You can verify that it works by using the domain
name in your browser instead of your IP address at this point:
[http://rife2.hopto.org](http://rife2.hopto.org).

To use a free Let's Encrypt SSL certificate, you have to install their `certbot`
tool as such:

```console
snap install core
snap install --classic certbot
```

Once that is done, you can configure nginx to use an SSL certificate for your
hostname in once command:

```console
/snap/bin/certbot --nginx -d rife2.hopto.org
```

If you're curious, you can look at the nginx site configuration, and you'll see
that certbot has made all the required changes and even set up http to https
redirection.

_Congratulations, you now have a fully working public RIFE2 web application!_

### Disable the 8080 firewall rule

Finally, just to tidy up any loose ends, you can now remove the `TCP 8080`
incoming rule in the Hetzner firewall. You'll not be needing it anymore because
nginx is proxying everything through ports 80 and 443.

### Tell your application you're using a reverse proxy

As far are RIFE2 is concerned, your application is using the `http` protocol,
and not the `https` one. You can change the root URL that RIFE2 uses to generate
URLs by setting your own through `RifeConfig.engine().setProxyRootUrl()`.

For example:

```java
import rife.config.RifeConfig;

public class HelloAll extends Site {
  public void setup() {
    RifeConfig.engine().setProxyRootUrl("https://rife2.hopto.org");
    // ...
  }
  // public static void main ...
}
```

RIFE2 also takes the scheme of the request from that URL, so behind an https
proxy `c.scheme()` returns `https`, `c.secure()` returns `true`, and the
cookies RIFE2 sets itself, like the [authentication](Authentication-Sessions)
and [CSRF](CSRF-Protection) cookies, are marked `Secure`.

> **NOTE:** This scheme handling is available as of RIFE2 v1.11.

> **NOTE:** The example above changes the root URL even when you're running in
> development mode on your local machine. You can look into using [Hierarchical Properties](Hierarchical-Properties)
> in order to only activate this configuration when running in production.

---

*Next learn more about [GraalVM Native Image](GraalVM-Native-Image)*