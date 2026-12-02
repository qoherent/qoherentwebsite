---
title: "How the Integration of AI In Radio Enables Intelligent Transportation Systems"
date: "2026-12-01"
draft: false
cover:
    # image img/example.jpg
    alt: 'How the Integration of AI In Radio Enables Intelligent Transportation Systems'
    caption: 'Sensing, spectrum coordination, and smarter roads.'
tags: ['AI', 'SDR', 'ITS', 'V2X']
categories: ['articles']
---

## The Challenges of Urban Growth

The growth and development of cities create a continual challenge and pressure to build, maintain and adjust infrastructure. Increased density in urban areas and the need for safe, fast and reliable ways of commuting rise concurrently. But the needs of roadways, bike lanes, and walkways usually conflict and compete with each other.

There are only so many lanes that can be added to a highway, bike lanes that can be created and pedestrian paths that can be built. Managing the complexity and congestion will require advanced coordination and adaptive traffic control. These challenges can be solved with Intelligent Transportation Systems (ITS).

{{< image src="images/intersection.jpeg" caption="" alt="Aerial view of a busy multi-lane intersection with buses and cars" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="Busy intersection"  webp="false" >}}

Powered by strategically placed sensors, communication systems, and machine learning, ITS captures and processes data transmitted from devices placed along roadways, public spaces, and within moving vehicles. This is possible because of the Internet of Things (IoT), the term for the ongoing global proliferation of devices, such as the cell phone you might be reading these very words on, with 41.1 billion devices expected to be online by 2030.

{{< toc >}}

## How ITS Works

Sensor data from IoT devices, combined with fixed and mobile radars, are gathered wirelessly to provide an ITS with visibility of a transportation environment. Machine learning algorithms applied to sensor data can be used to identify, classify, and track objects, creating a digital model of the physical world overlaid in a real-time environment to analyze and make predictions. These models, called “digital twins”, enable vehicle tracking, traffic flow analysis, and violation detection. These capabilities equip an ITS to optimally coordinate the flow of vehicles, reducing safety risks, congestion and accidents.

There are many ways ITS can coordinate vehicles, with three levels of detection: sensing, decision and response. The system collects raw data, determines how to respond to the environment and then transmits that response throughout the network.

At the sensing level, serving as the system’s eyes, there are loop detectors in pavement, cameras, radar, lidar, and GPS. Data can be passed through to vehicles with corresponding receptors to broadcast and track their speed and location. Additional sensors can be placed within infrastructure - for pavement temperature and surface condition, which can be used to create variable speed limits according to conditions. For example, during a hailstorm, the speed limit can be dynamically set 20km/h lower as freezing rain covers roads. That data can also then be a cue to send road crews to effectively salt high traffic and especially severe zones.

At the decision layer, where data is processed, the information gathered by the sensors is sent to traffic management centers, which then run optimization models and algorithms that coordinate and direct traffic by predicting the flow of vehicles, people and hazards. If there is an accident on the road, in addition to getting crowd data via preexisting apps like Waze, cars can be directed to preemptively switch lanes to reduce congestion and take an alternate route.

Then at the response layer is the front-end of traffic management, where drivers can directly observe and trace the effects of technology. Here, people will see:

* **Adaptive signal control systems** - which changes the timing of traffic lights based on the flow of traffic.
  * Giving buses and trams early green lights
  * Lengthening duration of red lights to prevent cars getting stuck in the middle of intersections during rush hour
* **Ramp Metering** - using signals on busy highways to ensure smooth and safe merging
* **Dynamic Messages to drivers** - alerting drivers to take heed to relevant things on the road
* **Lane Control** - Such as reversible lanes and/or hard shoulder running
* **Direct Vehicle Messages** - In car warnings (EMS approaching, work zone ahead, etc)
* **Automated Enforcement** - Speed, red light and bus lane cameras that automatically issues tickets for offending drivers

{{< image src="images/How ITS Works_Traffic Management Centers.jpeg" caption="" alt="How ITS works: traffic management centers coordinating signals and messages" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="Traffic Management Centers"  webp="false" >}}

The result is commuters getting to and from work safely and in faster times, allowing them to be more productive with the extra time gained, whether it be from being able to sleep more after a long day’s work, spending more time with family and children, or avoiding the frustration of gridlock.

This data gives city planners a new lens to view traffic, enabling informed planning and better infrastructure building. Bike lanes, bus stops and such can be added in optimal places based on crossreferencing the directly observable activity of the community with the data collected by the network, creating faster and safer travel.

## Coordinating Complex Communication Systems

The systems of old had short range and single functions in each node. Think of a toll at a bridge. The tech stack of the past has short ranges of just 100m as well, good for the needs back then, but will not suffice in a world of thousands of moving devices in an area.

Advanced ITS increases the range of legacy systems by ten fold and more than doubles the amount of data that can be transmitted between devices. This creates new markets, functionality and the ability to respond to increasing demand.

**Technical Characteristics of Legacy ITS and Advanced ITS**

| Items | Legacy ITS | Advanced ITS |
| --- | --- | --- |
| Radiocommunication Technology | CEN DSRC tolling<br>HDR DSRC tolling<br>TTA DSRC tolling<br>ETC 2.0 including DSRC tolling (ARIB STD-T75)<br>FM Multiplex Broadcasting (VICS)<br>Radio Beacon (VICS) | ETSI ITS-G5 (IEEE 802.11p)<br>WAVE (IEEE 802.11p)<br>ITS Connect (ARIB STD-T109)<br>LTE based V2X (3GPP 36-series Rel.14 and beyond) |
| Vehicular networking | V2I | V2I<br>V2V<br>V2P<br>V2N |
| Radio performance | Radio coverage: Max. 100 m<br>Data rate: ~ 4 Mbit/s<br>Packet size: ~ 100 bytes | Radio coverage (with line-of-sight): Max. 1,000m<br>Data rate: Max. 27 Mbit/s<br>Packet size: Max. 2 kbytes<br>Latency: within 100 ms / within 1,000 ms for V2P |

*(From the International Telecommunication Union: <https://www.itu.int/dms_pub/itu-r/opb/rep/R-REP-M.2445-2018-PDF-E.pdf>)*

Advanced ITS uses the above technology to build on top of networks with preexisting technology to enable vehicle to vehicle (V2V) and vehicle to infrastructure (V2I) communications. In North America this is called V2X, vehicle to everything communications, taking the form of data moving based on IEEE 802.11p/WAVE technology in 5.9GHz.

Advanced ITS can be built on top of complex communications networks that consist of numerous devices, sharing large amounts of data among one another. Next-generation vehicles connected to these networks may share everything from telemetry to video streams. Implementations of distributed sensors can transmit many channels of measurement data to an ITS. Each device sending information into the ITS may have different communication needs. Some devices require ultra-high bandwidth and high throughput streaming of data. Other devices do not need throughput but require consistent low latency.

### JCAS

This can take the form of Joint Communication and Sensing (JCAS), which uses communications infrastructure for sensing, and in some cases, integrates legacy infrastructure into the network. Each sensor becomes a node that can create, sense, retrieve and send across its network. The nodes altogether create a sensory mesh over the area of a network. This unlocks the possibilities of:

* **Radars for Urban Applications** - short-range object detection in dense environments near intersections
* **Object and Motion Tracking** - multistatic tracking across network nodes for increased accuracy than from a single sensor
* **Environmental Awareness** - detecting things like slick pavement, fog, hidden pedestrians

JCAS can then be used to classify things in its environment through the detection and analysis of radio waves, gaining insight directly from signals and not from images, video streams, or other data. AI would instead measure the characteristics of the waves - phase, amplitude and Doppler shifts to create pattern recognition, like foot traffic and vehicle types. AI enables this by learning an object signature and distinct frequency, filtering out noise in dense environments, and predicting motion trajectories.

{{< image src="images/JCAS.png" caption="" alt="Joint Communication and Sensing (JCAS) diagram" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="JCAS"  webp="false" >}}

### Spectrum Coordination

A surge in traffic in one location may result in multiple devices communicating at the same time on a limited wireless spectrum. AI, when fed data from the ITS, can coordinate the sharing of spectrum between users with competing requirements. Network configurations can be optimized in real-time based on traffic, resolving potential conflicts and drops in efficiency. By ensuring optimal network operation, an ITS can maximize its impact on enabling efficient and safe coordination between different methods of transportation.

### Coordinated Responses

Increased sensing capabilities creates situational intelligence across a whole network, allowing proactive action instead of reactive ones. Each piece becomes a node in a greater whole, but transmitting and sending data, leading to greater safety and optimization according to conditions.

For example, there can be an accident on a highway just before rush hour begins. An advanced ITS can coordinate self-driving cars to navigate around it at a minimal loss of speed, at the very least removing the effect of humans reflexively rubbernecking at a crash site. In addition, workers that end their shifts early can be redirected to smaller roads to reduce traffic for others leaving at rush hour, creating a result where everyone gets home in a reasonable time.

Finally, EMS arriving will be aided by the ambulance sending signals through the network as its sirens turn on for cars to move out of the way. In emergency situations, a two minute window can be the difference between life or death.

{{< image src="images/Coordinated Responses.jpeg" caption="" alt="Coordinated emergency response across a connected transportation network" height="" width="" position="center" command="fill" option="q100" class="img-fluid" title="Coordinated Responses"  webp="false" >}}

## Conclusion

By incorporating machine learning within advanced sensing and communication capabilities, cities can build robust ITS to meet the growing need for safe and efficient transportation management. As urban design is rethought and new forms of transportation emerge, the sensing and communications technologies that enable ITS in cities must be robust enough to keep pace with change.

This is where platforms like Qoherent's Radio Intelligence Apps (RIA) become essential. RIA is an AI development automation platform specifically designed for engineers building next-generation wireless communications and sensing technologies. Rather than starting from scratch, engineers can use RIA's comprehensive toolset to create datasets of recorded and synthesized baseband radio frequency signals, build robust machine learning models, and thoroughly test them before deployment.

For ITS applications specifically, this means faster development cycles for the AI systems that power traffic optimization, vehicle coordination, and emergency response - ultimately helping cities implement these life-saving and efficiency-improving technologies more quickly and reliably.

To see our offerings, go to [qoherent.ai](https://qoherent.ai).
