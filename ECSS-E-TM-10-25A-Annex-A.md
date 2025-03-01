## Overview

Annex A of ECSS-E-TM-10-25 represents the formal _Data Model_ that can be used to develop software that is to be considered compliant with the technical memorandum. The _Data Model_ is defined in the form of [Unified Modeling Language (UML) version 2](http://uml.org) class diagrams, using the [MagicDraw](http://www.nomagic.com/products/magicdraw.html) tool. The _Data Model_ can be accessed upon request from the European Space Agency by sending an email to ocdt-support@esa.int. The _Data Model_ is only made available to persons and organizations that reside in one of the ESA member states.

## CDP4-COMET-SDK

The CDP4-COMET-SDK is a C# implementation of Annex A and Annex C. The majority of the code has been generated from the UML model using tools built in-house by the [STARIONGROUP](https://www.stariongroup.eu). The UML model is not part of the repository; The CDP4-COMET-SDK is a transformation of the _Data Model_ into C# classes, as such, the UML model is not required to create software based on Annex A.

## Data Model

The _Data Model_ is structured as a true object-oriented ontology-like class hierarchy. It is limited to a single inheritance in the main class generalization / specialization tree. There is one root abstract class from which all classes derive, this class is called [Thing](https://github.com/STARIONGROUP/COMET-SDK-Community-Edition/blob/master/COMETCommon/Poco/Thing.cs). Even though the UML model makes use of multiple-inheritance, the _extra_ super classes in these cases are annotated with the _Mixin_ stereotype. In implementations such as the CDP4-COMET-SDK _Mixin_ classes are implemented as Interfaces.