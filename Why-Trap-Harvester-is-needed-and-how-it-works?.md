# Why it's needed and how it works?

## Usual SNMP-Trap Receiver
![Usual SNMP-Trap Receiver](https://github.com/Pavel-Polyakov/trapharvester/blob/master/Img/Image1.png?raw=true)

Some systems receive it, parse, and send the message for each SNMP-Trap. It's easy and fast. This is ok when you don’t have many devices and the links between them are stable. But when just one link starts flapping (down and up at several times per minute) — you will begin to receive a lot of messages. And what happens when 10 links flap at the same time?

For example, in our network, when we had issues on trunk optics there were situations when my mailbox received about 100 (or even more) messages for just one problem. If the problem continues — I continue receiving messages. So I am forced to erase all the mail and then make a conclusion about what happened.

The process was terrible and very uncomfortable. And it was the reason why I started working on this project, TrapHarvester.

## Trap Harvester
![Trap Harvester](https://github.com/Pavel-Polyakov/trapharvester/blob/master/Img/Image2.png)

The TrapHarvester is also a trap-receiving system. But notifications are sent a different way.

<ol>
<li>First, when TrapHarvester receives the trap it parses it and adds it to the DataBase storage.</li>
<li>At the same time, it adds a trap to the notification Queue and start the threshold timer (by default it's 30 seconds).</li> 
<li>When the timer is over, the system checks if this was the last trap from this host?</li>
<li>If so, TrapHarvester grabs all the unsent traps from the host, analyzes them, applies the needed filters, and sends a combined message.</li>
</ol>
So, for example, instead of receiving eight messages you only receive two. And when ten links are flapping between two routers —instead of 80 emails — you receive just two! It's fantastic. When I deployed it in our network, I was shocked and very satisfied. Monitoring became much easier and faster. 

The TrapHarvester system is useful and flexible. You can try it yourself, because it's free and easy. <a href="https://github.com/Pavel-Polyakov/trapharvester/wiki/Installing-manual">Just read the full installation manual</a>. If you have any thoughts about it, please don’t hesitate to contact me.

Thanks for reading!