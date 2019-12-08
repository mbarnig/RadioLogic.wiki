To make your diskstation, hosting the [RadioLogicArchive](https://github.com/mbarnig/RadioLogic/tree/master/RadioLogicArchive), accessible from the Internet, you must choose between two options:

1. you opt for a business Internet access, for example, from POST Luxembourg, a [Direct Internet Access](https://www.post.lu/independants-et-pme/catalogue-produits/internet/dia) (DIA) for SMB (small- and medium-sized business) or an ICT solution for a large business. You are a happy user and you can skip the present lesson. All problems will be solved by your Internet provider.

2. you want to use your residential Internet access. In this case some efforts are required to become a happy user. You must intervene at several levels:

* you must check that the upload speed of your Internet access is high, because downloading content from your diskstation by a remote Internet user corresponds to upload traffic on your Internet connection. This is usually only feasible with an optic  fiber access. 
* you must subscribe to a public IP address. Most Internet providers only provide dynamic public IP adresses, as an option, for residential customers. The following figure shows an extract from an account webpage related to a residential BAMBOO L subscription at [POST Luxembourg](https://www.post.lu/en/particuliers/bamboo/offres). The costs for a public IP address are less than 2 euros.

![internet-account-mypost](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/internet-account-mypost.jpg)

* you must register a domain name with a DNS provider that supports dynamic IP addresses. The domain name *radiologic.fr* is registered at the [DNS-Stock](https://www.vo.lu/Residential/Domains/), operated by [Visual Online](https://www.vo.lu) in Luxembourg.

![radiologic-dns-stock](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/radiologic-dns-stock.jpg)

* you must own a router that notifys the DNS registrar when the dynamic IP address changes to update the configuration routing files. A great router which support this feature is the [Fritzbox](https://en.avm.de/products/fritzbox/) from AVM Germany. The next figure shows to set up the Fritzbox to notify the changes.

![fritzbox-ip-notification](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/fritzbox-ip-notification.jpg)

If you need to change more than a single domain name when the IP address changes, you must configure the router to send the notification to an intermediate server, which sends a sequence of change requests to the registrar for each domain name. This can be easely done with a small php script that is hosted in the webserver of the Synology diskstation.

![ip-change](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/ip-change.jpg)


* you must open the TCP ports used by Orthanc in your firewall. A first firewall is activated in your router. The following figure shows how to manage the TCP ports in the Fritzbox.

![firewall-ports](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/firewall-ports.jpg)

If your firewall in the diskstation is also activated, the Orthanc ports must also be configured in the related panel.

![synology-firewall](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/synology-firewall.jpg)

* if you want to route more than a single domain name to your diskstation, you need to execute an additional task. A reverse proxy is required which redirects incoming HTTP requests to the wanted TCP port, based on the URL icluded in the HTTP header. The Synology diskstation provides an embedded reverse proxy (open-source [nginx server](https://www.nginx.com)) which can do this job. The following figure shows how to configure the reverse proxy.

![reverse-proxy](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/reverse-proxy.jpg)

An overview of the complete Internet access is shown in the next figure.

![internet-access-overview](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/internet-access-overview.jpg)

If you want to add some icing on the cake, you can install an SSL certificate for your domain name and configure some other security features. [Lesson 8](https://github.com/mbarnig/RadioLogic/wiki/Security-&-SSL) will tell you how to do it.

