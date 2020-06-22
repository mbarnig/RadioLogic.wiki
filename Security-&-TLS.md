### X509 certificates

Transport Layer Security ([TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security)) and its now-deprecated predecessor, Secure Sockets Layer (SSL), are cryptographic security protocols, designed to provide privacy, authentication, and integrity to Internet communications.

A few years ago, obtaining a [X509 certificate](https://en.wikipedia.org/wiki/X.509) for Transport Layer Security was a synonym for relatively high costs and for complex procedures.

In April 2016, a non-profit certificate authority, [Let's Encrypt](https://en.wikipedia.org/wiki/Let%27s_Encrypt), 
run by the [Internet Security Research Group](https://en.wikipedia.org/wiki/Internet_Security_Research_Group) (ISRG), started to provide X.509 TLS certificates at no charge.

The certificates are valid for 90 days, during which renewal can take place at any time. The offer is accompanied by an automated process designed to overcome manual creation, validation, signing, installation, and renewal of certificates for secure websites.

The TCP ports 80 and 443 must be open from the Internet to allow the auto-renewal of the Let's Encrpyt Certificates.

The next figures show how to add a new Let's Encrypt certificate on a Synology diskstation for the domain `radiologic.fr`.

![letsencrypt-1](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/letsencrypt-1.jpg)

![letsencrypt-2](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/letsencrypt-2.jpg)

![letsencrypt-3](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/letsencrypt-3.jpg)

The following figure shows valid certificates for several web domains installed on a Synology diskstation.

![x509-certificates](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/x509-certificates.jpg)

Useful security features available in the Synology diskstation are:

#### 1. [Denial-of-Service](https://mariushosting.com/how-to-enable-dos-protection-on-synology-nas/) (DoS) protection

![denial-of-service](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/denial-of-service.jpg)

#### 2. IP address auto-blocking with failed login attempts

![auto-block](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/auto-block.jpg)

#### 3. Location-based firewall rules

![firewall-rules](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/firewall-rules.jpg)

Select countries which are allowed to access the diskstation (or countries which are denied).

![location-based-firewall](https://github.com/mbarnig/RadioLogic/blob/master/Pictures/location-based-firewall.jpg)

If you arrive here at the end of lesson 8, you have learned how to install and operate a performant and secure RadioLogicArchive, based on the Orthanc ecosystem for medical imaging. In the next lesson you will learn how to [develop some plugins](https://github.com/mbarnig/RadioLogic/wiki/NanoPlugin) for your archive.

### Cybersecurity
Cybersecurity

In June 2020, the helpdesk of my Internet provider, [POST Luxembourg](https://www.post.lu/particuliers/internet/securite-web), informed me that [CIRCL](https://www.circl.lu/) (Computer Incident Response Center Luxembourg) reported a potential security risk on my Internet access, because an open port 4242 was detected during their regular threat tests. CIRCL is is a government-driven initiative designed to gather, review, report and respond to computer security threats and incidents in Luxembourg. CIRCL is operated by the economic interest group [SECURITYMADEIN.LU](https://securitymadein.lu/), which is also the host organization for [CASES](https://www.cases.lu/) (Cyberworld Awareness and Security Enhancement Services - Luxembourg) and for [C3](https://www.c-3.lu/) (Cyber Competence Center of Luxembourg). I informed the multidisciplinary CIRCL team that I run an Orthanc server in a diskstation connected to Internet, which uses ports 8042 and 4242 for incoming and outgoing communications. The experts were grateful for the valuable feedback and concluded that no sensitive personal data are at risk.

I appreciate the great work done by the luxembourgish public cybersecurity actors. IT security is of great importance for the medical sector.

### Links
* [How to Secure Your Synology NAS from Ransomware](https://www.howtogeek.com/435452/how-to-secure-your-synology-nas-from-ransomware/), by Josh Hendrickson


