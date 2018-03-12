# General

Location: GEN
## authorization

Detections: 
* MQE0002: General authorization exception
## configuration

Detections: 
* MQE0003: General configuration exception
* MQE0000: General configuration is unrecognized
## parse

Detections: 
* MQE0004: General parse exception
## processing

Detections: 
* MQE0005: General processing exception
# HL7

Location: HL7
# Message Header

Location: MSH
## accept ack type

HL7 Field: MSH-15
Codest Type: Acknowledgement Type
Detections: 
* MQE0006: Message Header accept ack type is missing
## app ack type

HL7 Field: MSH-16
Codest Type: Acknowledgement Type
Detections: 
* MQE0410: Message Header app ack type is missing
## message control id

HL7 Field: MSH-10
Detections: 
* MQE0014: Message Header message control id is missing
## message date

HL7 Field: MSH-7
Detections: 
* MQE0015: Message Header message date is in future
* MQE0016: Message Header message date is invalid
* MQE0017: Message Header message date is missing
* MQE0526: Message Header message date is not precise
* MQE0527: Message Header message date is missing timezone
* MQE0531: Message Header message date is an unexpected format
## message profile id

HL7 Field: MSH-21
Detections: 
* MQE0439: Message Header message profile id is missing
## message trigger

HL7 Field: MSH-9.2
Detections: 
* MQE0018: Message Header message trigger is missing
## message type

HL7 Field: MSH-9.1
Detections: 
* MQE0020: Message Header message type is missing
## processing id

HL7 Field: MSH-11
Detections: 
* MQE0023: Message Header processing id is missing
## receiving application

HL7 Field: MSH-5
Detections: 
* MQE0030: Message Header receiving application is missing
## receiving facility

HL7 Field: MSH-6
Detections: 
* MQE0032: Message Header receiving facility is missing
## sending application

HL7 Field: MSH-3
Detections: 
* MQE0035: Message Header sending application is missing
## sending facility

HL7 Field: MSH-4
Detections: 
* MQE0037: Message Header sending facility is missing
## version

HL7 Field: MSH-12
Detections: 
* MQE0038: Message Header version is missing
* MQE0039: Message Header version is unrecognized
* MQE0523: Message Header version is invalid
## sending responsible organization

HL7 Field: MSH-22
Detections: 
* MQE0556: Message Header sending responsible organization is missing
# HL7 NK1

Location: NK1
# HL7 OBX

Location: OBX
# HL7 ORC

Location: ORC
# HL7 PD1

Location: PD1
# HL7 PID

Location: PID
# HL7 PV1

Location: PV1
# HL7 RXA

Location: RXA
# HL7 RXR

Location: RXR
# Next-of-kin

Location: NK1
## address

HL7 Field: NK1-4
Detections: 
* MQE0056: Next-of-kin address is different from patient address
* MQE0057: Next-of-kin address is missing
## address city

HL7 Field: NK1-4.3
Detections: 
* MQE0058: Next-of-kin address city is invalid
* MQE0059: Next-of-kin address city is missing
## address country

HL7 Field: NK1-4.6
Detections: 
* MQE0060: Next-of-kin address country is deprecated
* MQE0061: Next-of-kin address country is ignored
* MQE0062: Next-of-kin address country is invalid
* MQE0063: Next-of-kin address country is missing
* MQE0064: Next-of-kin address country is unrecognized
## address county

HL7 Field: NK1-4.9
Detections: 
* MQE0065: Next-of-kin address county is deprecated
* MQE0066: Next-of-kin address county is ignored
* MQE0067: Next-of-kin address county is invalid
* MQE0068: Next-of-kin address county is missing
* MQE0069: Next-of-kin address county is unrecognized
## address state

HL7 Field: NK1-4.4
Detections: 
* MQE0070: Next-of-kin address state is deprecated
* MQE0071: Next-of-kin address state is ignored
* MQE0072: Next-of-kin address state is invalid
* MQE0073: Next-of-kin address state is missing
* MQE0074: Next-of-kin address state is unrecognized
## address street

HL7 Field: NK1-4.1
Detections: 
* MQE0075: Next-of-kin address street is missing
## address street2

HL7 Field: NK1-4.2
Detections: 
* MQE0076: Next-of-kin address street2 is missing
## address type

HL7 Field: NK1-4.7
Codest Type: Address Type
Detections: 
* MQE0395: Next-of-kin address type is deprecated
* MQE0396: Next-of-kin address type is ignored
* MQE0397: Next-of-kin address type is invalid
* MQE0398: Next-of-kin address type is missing
* MQE0399: Next-of-kin address type is unrecognized
* MQE0522: Next-of-kin address type is valued bad address
## address zip

HL7 Field: NK1-4.5
Detections: 
* MQE0077: Next-of-kin address zip is invalid
* MQE0078: Next-of-kin address zip is missing
## name

HL7 Field: NK1-2
Detections: 
* MQE0079: Next-of-kin name is missing
## name first

HL7 Field: NK1-2.1
Detections: 
* MQE0080: Next-of-kin name first is missing
## name last

HL7 Field: NK1-2.2
Detections: 
* MQE0081: Next-of-kin name last is missing
## phone number

HL7 Field: NK1-5
Detections: 
* MQE0082: Next-of-kin phone number is incomplete
* MQE0083: Next-of-kin phone number is invalid
* MQE0084: Next-of-kin phone number is missing
## relationship

HL7 Field: NK1-3
Codest Type: Person Relationship
Detections: 
* MQE0085: Next-of-kin relationship is deprecated
* MQE0086: Next-of-kin relationship is ignored
* MQE0087: Next-of-kin relationship is invalid
* MQE0088: Next-of-kin relationship is missing
* MQE0089: Next-of-kin relationship is not responsible party
* MQE0485: Next-of-kin relationship is unexpected
* MQE0090: Next-of-kin relationship is unrecognized
## SSN

HL7 Field: NK1-33
Detections: 
* MQE0091: Next-of-kin SSN is missing
# Observation

Location: OBX
## value type

HL7 Field: OBX-2
Codest Type: HL7 Value Type
Detections: 
* MQE0470: Observation value type is deprecated
* MQE0471: Observation value type is ignored
* MQE0472: Observation value type is invalid
* MQE0473: Observation value type is missing
* MQE0474: Observation value type is unrecognized
## identifier code

HL7 Field: OBX-3
Codest Type: Observation Identifier
Detections: 
* MQE0475: Observation identifier code is deprecated
* MQE0476: Observation identifier code is ignored
* MQE0477: Observation identifier code is invalid
* MQE0478: Observation identifier code is missing
* MQE0479: Observation identifier code is unrecognized
## value

HL7 Field: OBX
Detections: 
* MQE0532: Observation value is missing
* MQE0480: Observation value is missing
## date time of observation

HL7 Field: OBX-14
Detections: 
* MQE0481: Observation date time of observation is missing
* MQE0482: Observation date time of observation is invalid
# Patient

Location: PID
## address

HL7 Field: PID-11
Detections: 
* MQE0092: Patient address is missing
## address city

HL7 Field: PID-11.3
Detections: 
* MQE0093: Patient address city is invalid
* MQE0094: Patient address city is missing
## address country

HL7 Field: PID-11.6
Detections: 
* MQE0095: Patient address country is deprecated
* MQE0096: Patient address country is ignored
* MQE0097: Patient address country is invalid
* MQE0098: Patient address country is missing
* MQE0099: Patient address country is unrecognized
## address county

HL7 Field: PID-11.9
Detections: 
* MQE0100: Patient address county is deprecated
* MQE0101: Patient address county is ignored
* MQE0102: Patient address county is invalid
* MQE0103: Patient address county is missing
* MQE0104: Patient address county is unrecognized
## address state

HL7 Field: PID-11.4
Detections: 
* MQE0105: Patient address state is deprecated
* MQE0106: Patient address state is ignored
* MQE0107: Patient address state is invalid
* MQE0108: Patient address state is missing
* MQE0109: Patient address state is unrecognized
## address street

HL7 Field: PID-11.1
Detections: 
* MQE0110: Patient address street is missing
## address street2

HL7 Field: PID-11.2
Detections: 
* MQE0111: Patient address street2 is missing
## address type

HL7 Field: PID-11.7
Codest Type: Address Type
Detections: 
* MQE0451: Patient address type is missing
* MQE0517: Patient address type is deprecated
* MQE0518: Patient address type is ignored
* MQE0519: Patient address type is invalid
* MQE0520: Patient address type is unrecognized
* MQE0521: Patient address type is valued bad address
## address zip

HL7 Field: PID-11.5
Detections: 
* MQE0112: Patient address zip is invalid
* MQE0113: Patient address zip is missing
## alias

HL7 Field: PID-5
Detections: 
* MQE0114: Patient alias is missing
## birth date

HL7 Field: PID-7
Detections: 
* MQE0115: Patient birth date is after submission
* MQE0116: Patient birth date is in future
* MQE0117: Patient birth date is invalid
* MQE0118: Patient birth date is missing
* MQE0119: Patient birth date is underage
* MQE0120: Patient birth date is very long ago
## birth indicator

HL7 Field: PID-24
Detections: 
* MQE0121: Patient birth indicator is invalid
* MQE0122: Patient birth indicator is missing
## birth order

HL7 Field: PID-25
Codest Type: Birth Order
Detections: 
* MQE0123: Patient birth order is invalid
* MQE0124: Patient birth order is missing
* MQE0125: Patient birth order is missing and multiple birth indicated
## birth place

HL7 Field: PID-23
Detections: 
* MQE0126: Patient birth place is missing
## birth registry id

HL7 Field: PID-3
Detections: 
* MQE0127: Patient birth registry id is invalid
* MQE0128: Patient birth registry id is missing
## class

HL7 Field: PV1-2
Codest Type: Patient Class
Detections: 
* MQE0374: Patient class is deprecated
* MQE0375: Patient class is ignored
* MQE0376: Patient class is invalid
* MQE0377: Patient class is missing
* MQE0378: Patient class is unrecognized
## death date

HL7 Field: PID-29
Detections: 
* MQE0129: Patient death date is before birth
* MQE0130: Patient death date is in future
* MQE0131: Patient death date is invalid
* MQE0132: Patient death date is missing
## death indicator

HL7 Field: PID-30
Detections: 
* MQE0133: Patient death indicator is inconsistent
* MQE0134: Patient death indicator is missing
## ethnicity

HL7 Field: PID-22
Codest Type: Patient Ethnicity
Detections: 
* MQE0135: Patient ethnicity is deprecated
* MQE0136: Patient ethnicity is ignored
* MQE0137: Patient ethnicity is invalid
* MQE0138: Patient ethnicity is missing
* MQE0139: Patient ethnicity is unrecognized
## gender

HL7 Field: PID-8
Codest Type: Patient Sex
Detections: 
* MQE0143: Patient gender is deprecated
* MQE0144: Patient gender is ignored
* MQE0145: Patient gender is invalid
* MQE0146: Patient gender is missing
* MQE0147: Patient gender is unrecognized
## guardian address

HL7 Field: NK1-4
Detections: 
* MQE0148: Patient guardian address is missing
## guardian address city

HL7 Field: NK1-4.3
Detections: 
* MQE0149: Patient guardian address city is missing
## guardian address state

HL7 Field: NK1-4.4
Detections: 
* MQE0150: Patient guardian address state is missing
## guardian address street

HL7 Field: NK1-4.1
Detections: 
* MQE0151: Patient guardian address street is missing
## guardian address zip

HL7 Field: NK1-4.5
Detections: 
* MQE0152: Patient guardian address zip is missing
## guardian name

HL7 Field: NK1-2
Detections: 
* MQE0155: Patient guardian name is missing
* MQE0156: Patient guardian name is same as underage patient
## guardian name first

HL7 Field: NK1-2.2
Detections: 
* MQE0153: Patient guardian name first is missing
## guardian name last

HL7 Field: NK1-2.1
Detections: 
* MQE0154: Patient guardian name last is missing
## guardian responsible party

HL7 Field: NK1
Detections: 
* MQE0157: Patient guardian responsible party is missing
## guardian phone

HL7 Field: NK1-5
Detections: 
* MQE0158: Patient guardian phone is missing
## guardian relationship

HL7 Field: NK1-3
Detections: 
* MQE0159: Patient guardian relationship is missing
## immunization registry status

HL7 Field: PD1-16
Detections: 
* MQE0160: Patient immunization registry status is deprecated
* MQE0161: Patient immunization registry status is ignored
* MQE0162: Patient immunization registry status is invalid
* MQE0163: Patient immunization registry status is missing
* MQE0164: Patient immunization registry status is unrecognized
## Medicaid number

HL7 Field: PID-3
Detections: 
* MQE0167: Patient Medicaid number is invalid
* MQE0168: Patient Medicaid number is missing
## middle name

HL7 Field: PID-5.3
Detections: 
* MQE0169: Patient middle name is missing
* MQE0546: Patient middle name is invalid
* MQE0170: Patient middle name may be initial
* MQE0528: Patient middle name is invalid
* MQE0529: Patient middle name is missing
## mother's maiden name

HL7 Field: PID-6.1
Detections: 
* MQE0171: Patient mother's maiden name is missing
* MQE0547: Patient mother's maiden name is invalid
* MQE0548: Patient mother's maiden name has junk name
* MQE0549: Patient mother's maiden name has invalid prefixes
* MQE0550: Patient mother's maiden name is too short
## name

HL7 Field: PID-5
Detections: 
* MQE0172: Patient name may be temporary newborn name
* MQE0551: Patient name may be test name
* MQE0173: Patient name has junk name
## name first

HL7 Field: PID-5.2
Detections: 
* MQE0140: Patient name first is invalid
* MQE0141: Patient name first is missing
* MQE0142: Patient name first may include middle initial
## name last

HL7 Field: PID-5.1
Detections: 
* MQE0165: Patient name last is invalid
* MQE0166: Patient name last is missing
## name type code

HL7 Field: PID-5.7
Codest Type: Person Name Type
Detections: 
* MQE0405: Patient name type code is deprecated
* MQE0406: Patient name type code is ignored
* MQE0407: Patient name type code is invalid
* MQE0408: Patient name type code is missing
* MQE0409: Patient name type code is unrecognized
* MQE0516: Patient name type code is not valued legal
## phone

HL7 Field: PID-13
Detections: 
* MQE0174: Patient phone is incomplete
* MQE0175: Patient phone is invalid
* MQE0176: Patient phone is missing
## phone tel use code

HL7 Field: PID-13.2
Codest Type: Telecommunication Use
Detections: 
* MQE0453: Patient phone tel use code is deprecated
* MQE0454: Patient phone tel use code is ignored
* MQE0455: Patient phone tel use code is invalid
* MQE0456: Patient phone tel use code is missing
* MQE0457: Patient phone tel use code is unrecognized
## phone tel equip code

HL7 Field: PID-13.3
Codest Type: Telecommunication Equipment
Detections: 
* MQE0458: Patient phone tel equip code is deprecated
* MQE0459: Patient phone tel equip code is ignored
* MQE0460: Patient phone tel equip code is invalid
* MQE0461: Patient phone tel equip code is missing
* MQE0462: Patient phone tel equip code is unrecognized
## primary facility id

HL7 Field: PD1-3.3
Detections: 
* MQE0177: Patient primary facility id is deprecated
* MQE0178: Patient primary facility id is ignored
* MQE0179: Patient primary facility id is invalid
* MQE0180: Patient primary facility id is missing
* MQE0181: Patient primary facility id is unrecognized
## primary facility name

HL7 Field: PD1-3.1
Detections: 
* MQE0182: Patient primary facility name is missing
## primary language

HL7 Field: PID-15
Codest Type: Person Language
Detections: 
* MQE0183: Patient primary language is deprecated
* MQE0184: Patient primary language is ignored
* MQE0185: Patient primary language is invalid
* MQE0186: Patient primary language is missing
* MQE0187: Patient primary language is unrecognized
## primary physician id

HL7 Field: PD1-4.1
Codest Type: Physician Number
Detections: 
* MQE0188: Patient primary physician id is deprecated
* MQE0189: Patient primary physician id is ignored
* MQE0190: Patient primary physician id is invalid
* MQE0191: Patient primary physician id is missing
* MQE0192: Patient primary physician id is unrecognized
## primary physician name

HL7 Field: PD1-4.2
Detections: 
* MQE0193: Patient primary physician name is missing
## protection indicator

HL7 Field: PD1-12
Codest Type: Patient Protection
Detections: 
* MQE0194: Patient protection indicator is deprecated
* MQE0195: Patient protection indicator is ignored
* MQE0196: Patient protection indicator is invalid
* MQE0197: Patient protection indicator is missing
* MQE0198: Patient protection indicator is unrecognized
* MQE0199: Patient protection indicator is valued as no
* MQE0200: Patient protection indicator is valued as yes
## publicity code

HL7 Field: PD1-11
Codest Type: Patient Publicity
Detections: 
* MQE0201: Patient publicity code is deprecated
* MQE0202: Patient publicity code is ignored
* MQE0203: Patient publicity code is invalid
* MQE0204: Patient publicity code is missing
* MQE0205: Patient publicity code is unrecognized
## race

HL7 Field: PID-10
Codest Type: Patient Race
Detections: 
* MQE0206: Patient race is deprecated
* MQE0207: Patient race is ignored
* MQE0208: Patient race is invalid
* MQE0209: Patient race is missing
* MQE0210: Patient race is unrecognized
## registry id

HL7 Field: PID-3
Detections: 
* MQE0211: Patient registry id is missing
* MQE0212: Patient registry id is unrecognized
## registry status

HL7 Field: PD1-16
Detections: 
* MQE0213: Patient registry status is deprecated
* MQE0214: Patient registry status is ignored
* MQE0215: Patient registry status is invalid
* MQE0216: Patient registry status is missing
* MQE0217: Patient registry status is unrecognized
## SSN

HL7 Field: PID-3
Detections: 
* MQE0218: Patient SSN is invalid
* MQE0219: Patient SSN is missing
## submitter id

HL7 Field: PID-3
Detections: 
* MQE0220: Patient submitter id is missing
## submitter id authority

HL7 Field: PID-3.4
Detections: 
* MQE0393: Patient submitter id authority is missing
## submitter id type code

HL7 Field: PID-3.5
Detections: 
* MQE0394: Patient submitter id type code is missing
* MQE0512: Patient submitter id type code is deprecated
* MQE0513: Patient submitter id type code is invalid
* MQE0514: Patient submitter id type code is unrecognized
* MQE0515: Patient submitter id type code is ignored
## system creation date

Detections: 
* MQE0530: Patient system creation date is missing
* MQE0552: Patient system creation date is in future
* MQE0533: Patient system creation date is before birth
## VFC effective date

HL7 Field: PV1-20.2
Detections: 
* MQE0221: Patient VFC effective date is before birth
* MQE0222: Patient VFC effective date is in future
* MQE0223: Patient VFC effective date is invalid
* MQE0224: Patient VFC effective date is missing
## VFC status

HL7 Field: PV1-20.1
Codest Type: Financial Status Code
Detections: 
* MQE0225: Patient VFC status is deprecated
* MQE0226: Patient VFC status is ignored
* MQE0227: Patient VFC status is invalid
* MQE0228: Patient VFC status is missing
* MQE0229: Patient VFC status is unrecognized
## WIC id

HL7 Field: PID-3
Detections: 
* MQE0230: Patient WIC id is invalid
* MQE0231: Patient WIC id is missing
## object

Detections: 
* MQE0545: Patient object is missing
# Vaccination

Location: VAC
## action code

HL7 Field: RXA-21
Codest Type: Vaccination Action Code
Detections: 
* MQE0232: Vaccination action code is deprecated
* MQE0233: Vaccination action code is ignored
* MQE0234: Vaccination action code is invalid
* MQE0235: Vaccination action code is missing
* MQE0236: Vaccination action code is unrecognized
* MQE0237: Vaccination action code is valued as add
* MQE0238: Vaccination action code is valued as add or update
* MQE0239: Vaccination action code is valued as delete
* MQE0240: Vaccination action code is valued as update
## admin code

HL7 Field: RXA-5
Codest Type: Vaccination CVX Code
Detections: 
* MQE0241: Vaccination admin code is deprecated
* MQE0242: Vaccination admin code is ignored
* MQE0243: Vaccination admin code is invalid
* MQE0491: Vaccination admin code is invalid for date administered
* MQE0244: Vaccination admin code is missing
* MQE0245: Vaccination admin code is not specific
* MQE0246: Vaccination admin code is not vaccine
* MQE0490: Vaccination admin code is unexpected for date administered
* MQE0247: Vaccination admin code is unrecognized
* MQE0248: Vaccination admin code is valued as not administered
* MQE0249: Vaccination admin code is valued as unknown
* MQE0250: Vaccination admin code may be variation of previously reported codes
* MQE0268: Vaccination admin code is valued as foreign
* MQE0553: Vaccination admin code is valued as foreign
## admin code table

HL7 Field: RXA-5
Detections: 
* MQE0483: Vaccination admin code table is missing
* MQE0484: Vaccination admin code table is invalid
## admin date

HL7 Field: RXA-3
Detections: 
* MQE0251: Vaccination admin date is after lot expiration date
* MQE0252: Vaccination admin date is after message submitted
* MQE0253: Vaccination admin date is after patient death date
* MQE0254: Vaccination admin date is after system entry date
* MQE0255: Vaccination admin date is before birth
* MQE0256: Vaccination admin date is before or after expected vaccine usage range
* MQE0257: Vaccination admin date is before or after licensed vaccine range
* MQE0258: Vaccination admin date is before or after when expected for patient age
* MQE0259: Vaccination admin date is before or after when valid for patient age
* MQE0260: Vaccination admin date is invalid
* MQE0261: Vaccination admin date is missing
* MQE0262: Vaccination admin date is on 15th day of month
* MQE0263: Vaccination admin date is on first day of month
* MQE0264: Vaccination admin date is on last day of month
* MQE0265: Vaccination admin date is reported late
## admin date end

HL7 Field: RXA-3
Detections: 
* MQE0266: Vaccination admin date end is different from start date
* MQE0267: Vaccination admin date end is missing
## administered amount

HL7 Field: RXA-6
Detections: 
* MQE0555: Vaccination administered amount is invalid
* MQE0554: Vaccination administered amount is missing
* MQE0270: Vaccination administered amount is valued as zero
* MQE0271: Vaccination administered amount is valued as unknown
## administered unit

HL7 Field: RXA-7
Codest Type: Administration Unit
Detections: 
* MQE0447: Vaccination administered unit is deprecated
* MQE0448: Vaccination administered unit is ignored
* MQE0449: Vaccination administered unit is invalid
* MQE0272: Vaccination administered unit is missing
* MQE0450: Vaccination administered unit is unrecognized
## body route

HL7 Field: RXR-1
Codest Type: Body Route
Detections: 
* MQE0273: Vaccination body route is deprecated
* MQE0274: Vaccination body route is ignored
* MQE0275: Vaccination body route is invalid
* MQE0276: Vaccination body route is invalid for vaccine indicated
* MQE0277: Vaccination body route is missing
* MQE0278: Vaccination body route is unrecognized
## body site

HL7 Field: RXR-2
Codest Type: Body Site
Detections: 
* MQE0279: Vaccination body site is deprecated
* MQE0280: Vaccination body site is ignored
* MQE0281: Vaccination body site is invalid
* MQE0282: Vaccination body site is invalid for vaccine indicated
* MQE0283: Vaccination body site is missing
* MQE0284: Vaccination body site is unrecognized
## completion status

HL7 Field: RXA-20
Codest Type: Vaccination Completion
Detections: 
* MQE0285: Vaccination completion status is deprecated
* MQE0286: Vaccination completion status is ignored
* MQE0287: Vaccination completion status is invalid
* MQE0288: Vaccination completion status is missing
* MQE0289: Vaccination completion status is unrecognized
* MQE0290: Vaccination completion status is valued as completed
* MQE0291: Vaccination completion status is valued as not administered
* MQE0292: Vaccination completion status is valued as partially administered
* MQE0293: Vaccination completion status is valued as refused
## confidentiality code

HL7 Field: ORC-28
Codest Type: Vaccination Confidentiality
Detections: 
* MQE0294: Vaccination confidentiality code is deprecated
* MQE0295: Vaccination confidentiality code is ignored
* MQE0296: Vaccination confidentiality code is invalid
* MQE0297: Vaccination confidentiality code is missing
* MQE0298: Vaccination confidentiality code is unrecognized
* MQE0299: Vaccination confidentiality code is valued as restricted
## CPT code

HL7 Field: RXA-5
Codest Type: Vaccination CPT Code
Detections: 
* MQE0300: Vaccination CPT code is deprecated
* MQE0301: Vaccination CPT code is ignored
* MQE0302: Vaccination CPT code is invalid
* MQE0489: Vaccination CPT code is invalid for date administered
* MQE0303: Vaccination CPT code is missing
* MQE0488: Vaccination CPT code is unexpected for date administered
* MQE0304: Vaccination CPT code is unrecognized
## CVX code

HL7 Field: RXA-5
Codest Type: Vaccination CVX Code
Detections: 
* MQE0305: Vaccination CVX code is deprecated
* MQE0306: Vaccination CVX code is ignored
* MQE0307: Vaccination CVX code is invalid
* MQE0487: Vaccination CVX code is invalid for date administered
* MQE0308: Vaccination CVX code is missing
* MQE0486: Vaccination CVX code is unexpected for date administered
* MQE0309: Vaccination CVX code is unrecognized
## CVX code and CPT code

HL7 Field: RXA-5
Detections: 
* MQE0310: Vaccination CVX code and CPT code are inconsistent
## facility id

HL7 Field: RXA-11.4
Detections: 
* MQE0311: Vaccination facility id is deprecated
* MQE0312: Vaccination facility id is ignored
* MQE0313: Vaccination facility id is invalid
* MQE0314: Vaccination facility id is missing
* MQE0315: Vaccination facility id is unrecognized
## facility name

HL7 Field: RXA-11.4
Detections: 
* MQE0316: Vaccination facility name is missing
## filler order number

HL7 Field: ORC-3
Detections: 
* MQE0379: Vaccination filler order number is deprecated
* MQE0380: Vaccination filler order number is ignored
* MQE0381: Vaccination filler order number is invalid
* MQE0382: Vaccination filler order number is missing
* MQE0383: Vaccination filler order number is unrecognized
## financial eligibility code

HL7 Field: OBX-5
Codest Type: Financial Status Code
Detections: 
* MQE0465: Vaccination financial eligibility code is deprecated
* MQE0466: Vaccination financial eligibility code is ignored
* MQE0467: Vaccination financial eligibility code is invalid
* MQE0468: Vaccination financial eligibility code is missing
* MQE0469: Vaccination financial eligibility code is unrecognized
## given by

HL7 Field: RXA-10
Detections: 
* MQE0317: Vaccination given by is deprecated
* MQE0318: Vaccination given by is ignored
* MQE0319: Vaccination given by is invalid
* MQE0320: Vaccination given by is missing
* MQE0321: Vaccination given by is unrecognized
## id

HL7 Field: ORC-3
Detections: 
* MQE0322: Vaccination id is missing
## id of receiver

HL7 Field: ORC-2
Detections: 
* MQE0323: Vaccination id of receiver is missing
* MQE0324: Vaccination id of receiver is unrecognized
## id of sender

HL7 Field: ORC-3
Detections: 
* MQE0325: Vaccination id of sender is missing
* MQE0326: Vaccination id of sender is unrecognized
## information source

HL7 Field: RXA-9
Codest Type: Vaccination Information Source
Detections: 
* MQE0327: Vaccination information source is administered but appears to historical
* MQE0328: Vaccination information source is deprecated
* MQE0329: Vaccination information source is historical but appears to be administered
* MQE0330: Vaccination information source is ignored
* MQE0331: Vaccination information source is invalid
* MQE0332: Vaccination information source is missing
* MQE0333: Vaccination information source is unrecognized
* MQE0334: Vaccination information source is valued as administered
* MQE0335: Vaccination information source is valued as historical
## VIS

HL7 Field: RXA-9
Detections: 
* MQE0542: Vaccination VIS is missing
* MQE0543: Vaccination VIS is unrecognized
## VIS Version Date

Detections: 
* MQE0503: Vaccination VIS Version Date is invalid
* MQE0504: Vaccination VIS Version Date is missing
* MQE0505: Vaccination VIS Version Date is unrecognized
* MQE0506: Vaccination VIS Version Date is in future
## VIS Delivery Date

Detections: 
* MQE0507: Vaccination VIS Delivery Date is invalid
* MQE0508: Vaccination VIS Delivery Date is missing
* MQE0509: Vaccination VIS Delivery Date is not admin date
* MQE0510: Vaccination VIS Delivery Date is before version date
* MQE0511: Vaccination VIS Delivery Date is after admin date
## VIS document type

Detections: 
* MQE0496: Vaccination VIS document type is deprecated
* MQE0497: Vaccination VIS document type is ignored
* MQE0498: Vaccination VIS document type is incorrect
* MQE0499: Vaccination VIS document type is invalid
* MQE0500: Vaccination VIS document type is missing
* MQE0501: Vaccination VIS document type is unrecognized
* MQE0502: Vaccination VIS document type is out-of-date
## VIS published date

Detections: 
* MQE0534: Vaccination VIS published date is missing
* MQE0535: Vaccination VIS published date is unrecognized
* MQE0536: Vaccination VIS published date is in future
* MQE0544: Vaccination VIS published date is invalid
## VIS presented date

Detections: 
* MQE0537: Vaccination VIS presented date is invalid
* MQE0538: Vaccination VIS presented date is missing
* MQE0539: Vaccination VIS presented date is not admin date
* MQE0540: Vaccination VIS presented date is before published date
* MQE0541: Vaccination VIS presented date is after admin date
## lot expiration date

HL7 Field: RXA-16
Detections: 
* MQE0336: Vaccination lot expiration date is invalid
* MQE0337: Vaccination lot expiration date is missing
## lot number

HL7 Field: RXA-15
Detections: 
* MQE0338: Vaccination lot number is invalid
* MQE0339: Vaccination lot number is missing
## manufacturer code

HL7 Field: RXA-17
Codest Type: Vaccination Manufacturer Code
Detections: 
* MQE0340: Vaccination manufacturer code is deprecated
* MQE0341: Vaccination manufacturer code is ignored
* MQE0342: Vaccination manufacturer code is invalid
* MQE0495: Vaccination manufacturer code is invalid for date administered
* MQE0343: Vaccination manufacturer code is missing
* MQE0494: Vaccination manufacturer code is unexpected for date administered
* MQE0344: Vaccination manufacturer code is unrecognized
## order control code

HL7 Field: ORC-1
Detections: 
* MQE0373: Vaccination order control code is deprecated
* MQE0369: Vaccination order control code is ignored
* MQE0370: Vaccination order control code is invalid
* MQE0371: Vaccination order control code is missing
* MQE0372: Vaccination order control code is unrecognized
## order facility id

HL7 Field: ORC-21
Detections: 
* MQE0442: Vaccination order facility id is deprecated
* MQE0443: Vaccination order facility id is ignored
* MQE0444: Vaccination order facility id is invalid
* MQE0445: Vaccination order facility id is missing
* MQE0446: Vaccination order facility id is unrecognized
## order facility name

HL7 Field: ORC-21
Detections: 
* MQE0441: Vaccination order facility name is missing
## ordered by

HL7 Field: XCN-12
Detections: 
* MQE0345: Vaccination ordered by is deprecated
* MQE0346: Vaccination ordered by is ignored
* MQE0347: Vaccination ordered by is invalid
* MQE0348: Vaccination ordered by is missing
* MQE0349: Vaccination ordered by is unrecognized
## placer order number

HL7 Field: ORC-2
Detections: 
* MQE0384: Vaccination placer order number is deprecated
* MQE0385: Vaccination placer order number is ignored
* MQE0386: Vaccination placer order number is invalid
* MQE0387: Vaccination placer order number is missing
* MQE0388: Vaccination placer order number is unrecognized
## product

HL7 Field: RXA-5
Codest Type: Vaccine Product
Detections: 
* MQE0350: Vaccination product is deprecated
* MQE0351: Vaccination product is invalid
* MQE0493: Vaccination product is invalid for date administered
* MQE0352: Vaccination product is missing
* MQE0492: Vaccination product is unexpected for date administered
* MQE0353: Vaccination product is unrecognized
## recorded by

HL7 Field: ORC-10
Detections: 
* MQE0354: Vaccination recorded by is deprecated
* MQE0355: Vaccination recorded by is ignored
* MQE0356: Vaccination recorded by is invalid
* MQE0357: Vaccination recorded by is missing
* MQE0358: Vaccination recorded by is unrecognized
## refusal reason

HL7 Field: RXA-18
Codest Type: Vaccination Refusal
Detections: 
* MQE0359: Vaccination refusal reason conflicts completion status
* MQE0360: Vaccination refusal reason is deprecated
* MQE0361: Vaccination refusal reason is ignored
* MQE0362: Vaccination refusal reason is invalid
* MQE0363: Vaccination refusal reason is missing
* MQE0364: Vaccination refusal reason is unrecognized
## system entry time

HL7 Field: RXA-22
Detections: 
* MQE0365: Vaccination system entry time is in future
* MQE0366: Vaccination system entry time is invalid
* MQE0367: Vaccination system entry time is missing
