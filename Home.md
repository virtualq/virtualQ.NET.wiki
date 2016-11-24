# Introduction

### General Requirements
- Compatible with .NET version 4.5
- Compile as DLL file

### Getting Started

- Create an account at https://dashboard.virtualq.io
- Create a Call Center
- Create at least one Line Group
- Create Service Lines 

> Note: _Line Groups_ can have several _Lines_ with the same properties like _EWT_ or _Number of Agents_. Instead of updating each line, you update the line group instead. In the simplest case, 1 _Line Group_ has 1 _Line_.

### Configuration
Get your API key from the virtualQ Dashboard. This key must be passed to the library to instantiate a client. 

**Method Call***

    VQNET virtualQ = new virtualQ([your api key])






