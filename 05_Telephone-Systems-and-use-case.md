# What Service does TBC provide and how it can be used by Telephone Systems
### TBC System recieves Requests from Telephone Systems with following URI pattern http://tbc.example.at/<feature>/<calledNumber>
### example from wildix PBX Dialplan set(foo=${CURL(http://tbc.example.at:8000/tbc/number=${called})})
### feature and called will must substited to tbc and calledNumber must be Substitued with the Number that initialy called to the Telephone System.
### TBC will check if a callforwing is set for that corresponding calledNumber and if the predefined time window matches when the Request is received
### if call forwarding entry matches TBC replies the destination number otherwise it will return the initialy calledNumber
### the replied destination number from TBC can be used by the PBX Systems and set to the destination for the call

# For what Systems does TBC provide Services?
### TBC offers a service via a REST Endpoint thus can be used from any System that has http get capabilities in dialplans
### e.g modern PBX Systems (Unified Communication Solutions), SBC (session boarder controllers)





