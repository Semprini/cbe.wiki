My micro-service reference architecture states that it is a mistake for companies to assign ownership of data entities to products. It is common, especially when implementing SOA to have a master of specific business entities. For example, the Customer entity may be owned by the CRM, Account may be owned by Billing etc. This is bad as the commercial off the shelf (COTS) products store data in a way specific to their inner workings and change with the different releases of the product. This has lead to the integration nightmare that many businesses face. ESBs have been used to combat this but unfortunately, far from reducing coupling this has just lead to a spiderweb of dependencies.

We must stop letting products own our data and start treating our data as it's own product. To do this we need a data model which can be de-normalized enough to service all contexts within the business but still obvious, extendable and versionable in it's own right.

The CBE projects goal is to provide a generic schema/API/persistence layer which can be used for all the common functions in an enterprise and extended for each industry/business.

[[https://github.com/Semprini/cbe/blob/master/docs/classParty.png]]
[[https://github.com/Semprini/cbe/blob/master/docs/classLocation.png]]
[[https://github.com/Semprini/cbe/blob/master/docs/classBusinessInteraction.png]]


The data model is designed to be extended for each industry/organization. PartyRole is the main abstract entity which concrete classes should be derived.

