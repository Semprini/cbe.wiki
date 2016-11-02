CBE is a realization of a cross industry standard data model. The app provides RESTful CRUD and administration for common business entities.

Sources: TM Fourum SID (Telco), IBM IFW (Finance/Banking), IAA (Insurance)

Entity Domains:
- Party - Entities relating to individuals and organizations and the roles they play
- Location - Entities for addresses and places
- Business interaction - Entities for how parties interact in the business

[[https://github.com/Semprini/cbe/blob/master/docs/classParty.png]]
[[https://github.com/Semprini/cbe/blob/master/docs/classParty.png]]
[[https://github.com/Semprini/cbe/blob/master/docs/classLocation.png)]]
[[https://github.com/Semprini/cbe/blob/master/docs/classBusinessInteraction.png)]]

The data model is designed to be extended for each industry/organization. PartyRole is the main abstract entity which concrete classes should be derived.

