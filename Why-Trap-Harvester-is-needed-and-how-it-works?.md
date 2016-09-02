# Why it's needed and how it works?

## Usual SNMP-Trap Receiver
![Usual SNMP-Trap Receiver](https://github.com/Pavel-Polyakov/trapharvester/blob/master/Img/Image1.png?raw=true)

How in common situation SNMP-Trap processed? 

Some system receive it, parse and send the message for each SNMP-Trap. It's easy and fast. All is ok when you have not so much devices and links between its are stable. But when just one link started flapping (down and up a several times per minute) — you as well started receive a lot of messages. And what's happened when 10 links flapped?

For example in our network when we have issues on trunk optics there was situations when my mailbox received about 100 (and even more) messages just for one problem. If the problem continuos — I continue received all the messages. So firstly I forced to erase all the mails and then do a conclusion — what's happened? 

It was terrible and very uncomfortably. And It was the reason why I started work on this project. Trap Harvester.


## Trap Harvester
![Trap Harvester](https://github.com/Pavel-Polyakov/trapharvester/blob/master/Img/Image2.png)

The Trap Harvester is also trap-receiver system. But notifications in it sent by the other way. 
<ol>
<li>Firstly, when it receive the trap — it parse it and add to the DataBase storage.</li>
<li>In the same time it add trap to the notification Queue and start the Threshold timer (by default it's 30 second).</li> 
<li>When timer is over the system check — is the trap last from this host?</li>
<li>If it's true — trap harvester grab all unsent traps from the host, analysis it and send combined message.</li>
</ol>
So, for example, instead of receiving 8 messages you get just 2. And when 10 links flapping between 2 routers — you receive instead 80 mails — just 2! It's fantastic. When I deployed it in our network I was shocked and very satisfied. Monitoring became a much easier and fastest.

You also can try it, because it's free and easy. <a href="https://github.com/Pavel-Polyakov/trapharvester/wiki/Installing-manual">Just read the fully installing manual.</a>