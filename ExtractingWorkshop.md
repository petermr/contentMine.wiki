# Workshop Session on extracting Facts

[back to workshop](https://github.com/petermr/contentMine/wiki/workshop1hour)

Workshop in two parts:

## "paper-based" 

Divide into groups of 6.

Participants are given paper copies (as separated sheets) of [[Open Access]] articles:

* [Evolution of Lions in Africa](http://www.biomedcentral.com/1471-2148/14/70) (10 separated pages)
* [Metabolism by Fungi](http://www.mdpi.com/2218-1989/2/1/39) (3-4 chosen pages)

Using coloured pens highlight - as precisely as possible - "entities" (terms/phrases) in the article relating to:

* species YELLOW
* places ORANGE
* times/dates and durations GREEN
* chemistry BLUE
* identifiers (i.e. a precise string used to identity a clearly defined object or concept) PINK
* rights, licences, ownership PURPLE

Each person to select a different pen, and work on separate page and then pass pages round

* Each person should articulate HOW they decided on each entity.
* Does the same entity always occur in the same syntactic form?

=================================================

LATER:
* we'll try to encode the rules for a machine.
* we'll get you (or demonstrator) to run a demo for finding species automatically

## sample of chemistry

The [[XHTML2STM]] example of [[Chemistry]] can be seen [here](https://bitbucket.org/petermr/xhtml2stm-dev/wiki/Home). It takes a dumb (paper) representation of an 10 step chemistry reaction and animates it in SVG. Chrome and Firefox work well.

=================================================

## automated extraction (only for 1-day workshop)

### SpeciesVisitor 

Run as demo for 1-hour workshop

1-day workshop: run [[SpeciesVisitor]] demo