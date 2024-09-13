# UML Diagrams

The below diagrams represent the project structure for the Audible Altimeter. The design choice
is made with testing in mind. Anything that requires direct communication with the hardware
components are to be placed in the [Embedded Library](#embedded-library). The Embedded Library
should aim to be as light as possible as this will be the project with the least amount of
unit and integration testing. Components with logic pertinent to the functionality of the
altimeter should be placed inside of the [General Library](#general-library). This will contain
the majority of the logic and will (hopefully) be the most tested section of the code. Finally,
the executable project will link against both projects and run the project.

## Top Level Design

To promote testability, the project is split into three sections, where the majority of the code
will exist in the [General Library](#general-library). The [General Library](#general-library)
and the [Embedded Library](#embedded-library) serve as an abstraction layer between talking to
hardware components and utilizing the hardware data in the code. The executable project will
then simply link both projects and reference `Runner::run()`.

![UML](./resources/AudibleAltimeterUML-TopLevel.drawio.svg)

## General Library

The general library has a header only dependency on the [Embedded Library](#embedded-library). It will only
reference the interfaces and the respective enumerations or structs used within them. Any
class requiring a link to the embedded library will not be allowed. The separation from the hardware
specific implementations allows us two primary benefits:

1. Unit testing general components.
2. Higher flexibility to swap in different hardware components over time.

![UML](./resources/AudibleAltimeterUML-GeneralLibrary.drawio.svg)

## Embedded Library
![UML](./resources/AudibleAltimeter-EmbeddedLibrary.drawio.svg)
