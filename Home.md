# Firewerx

## The Impetus

My employer, [Avvo](http://www.avvo.com), hosts lightning talks each months. Generally there are three to five presenters covering a range of topics; most are not work related and about varied topics such as Reading a room, Practical knot tying, and How to dig for the elusive Geoduck. 

The rules of lightning talks are:

1. Must be five minutes or less;
1. Slides should be useful;

When the call came out for presenters this time I started to consider what I could present. A glance around my desk showed the usual things, computer(s), synthesizers, micro-controller programming boards, and a Raspberry Pi 2.

Hmmm.

The Raspberry Pi has been sitting there running for a few months with little-to-no use. Could I do something simple and fun that could be presented in five minutes?

## The Idea

Recently I have been learning the [Phoenix Framework](http://www.phoenixframework.org/) using the [Elixir language](https://elixir-lang.org/). Could I get a Phoenix web service running on a Raspberry Pi?

If I could, what could it do that could be interesting enough to demo to a group of 10 - 30 coworkers of various disciplines?

One thing that makes Raspberry Pi's interesting is the set of 26 General Purpose Input / Output (GPIO) pins. These pins allow contact with physical devices at a very low level. So it's not like attaching a keyboard, mouse, or other USB peripheral; think LEDs or simple switches.

Fundamentally a GPIO pin is either on or off. When the pin is 'pulled high' there is a voltage present. The voltage is usually 3.3V or 5V DC. When the pin is 'pulled low' there is no voltage present. 

With an LED attached, when the pin is pulled high the LED will turn on; conversely when the pin is pulled low the LED will turn off.

This is the simple case of using a GPIO pin.


