# Parsers

Parsers for each IaC technology are defined in the [parsers](https://github.com/sr-lab/GLITCH/tree/main/glitch/parsers) module. Each parser should inherit from the class [`Parser`](https://github.com/sr-lab/GLITCH/blob/main/glitch/parsers/parser.py) and define the methods to parse a file, folder or module, which will return a `UnitBlock`, `Project` or `Module`, respectively. The parsers will read the content of the files they receive and generate a tree hierarchy as the one below.

<p align="center">
<img src="https://github.com/sr-lab/GLITCH/blob/main/images/tranformation_example.png?raw=true" />
</p>

# How to add a new IaC technology?

To add a new IaC technology there are three main steps:
1. Create a parser for the new technology as described [in the Parsers section](https://github.com/sr-lab/GLITCH/wiki/4.-How-to-add-new-IaC-technologies#parsers).
2. Add the technology in the [`Tech Enum`](https://github.com/sr-lab/GLITCH/blob/main/glitch/tech.py). When you add the technology in the Enum, the option to select this technology will be automatically added to the command-line tool.
3. Change the processing of the tech option in the [main file](https://github.com/sr-lab/GLITCH/blob/main/glitch/__main__.py) to consider the new technology and parser.
