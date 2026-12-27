# \<logo\> MDPML - MetaData and Properties Markup Language
![GitHub Release](https://img.shields.io/github/v/release/zhan2os1ks/mdpml?style=for-the-badge)  ![Static Badge](https://img.shields.io/badge/LICENSE-GNU_LGPL_v3.0-AD3FFC?style=for-the-badge)  ![GitHub Issues](https://img.shields.io/github/issues/zhan2os1ks/mdpml?style=for-the-badge)   ![GitHub branch status](https://img.shields.io/github/checks-status/zhan2os1ks/mdpml/main?style=for-the-badge)

Welcome to the world of simple human readable metadata! You want a simple metadata markup? Or you just need a simple universal way of defining properties, that people could use? Well, MDPML is perfect for you.
It's unbelievably bad, but it's also really good! And open-source!

## Syntax style
This is a specific human-readable syntax. This syntax is also really easy to interpret by a python code, which implies a smaller size and efficient execution.
The main goal of this syntax, is to

## Why MDPML and not XML or other meta files?
The main reason is the simplicity and gread readability of the syntax. Yes, xml is readable, but it's structure is pretty much tags, which is hard for some people to read.
This also implies a simle rule, one parameter per line. It's easy to spot and group properties together.

## Usage and Parser
A parser is a  piece of code that interprets a MDPML metadata or properties file and outputs a proccesed Python class or a XML-file. 
The parser is currently only written in python(v. <1.0), but we're going to add javascript support later.

This parser is really simple and can be intergrated ito almost any python code. This parser is also available as a python library.<sup>(link)</usp>  
> (The javascript/npm library and code would be available later.)  

```python
import pymdpml as mpl
mpl.parse("metadata.mdpml", "metadata.xml", "xml") 
# input, output, file type
```

This is an example code of how you could use the python library.
For more information and examples, please visit the wiki page of this repository.

## OS support
MDPML core features are cross-platform and the python library is os-independent. 
However, the specific parser commands and shell scripts are currently only supported on bash. Meaning that Linux, OS-X<sup>\*1</sup> and WSL<sup>\*1</sup> users are able to use those commands.
Windows and other platforms are going to be supported soon.
