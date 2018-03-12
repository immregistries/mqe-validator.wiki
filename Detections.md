# General

Location: GEN
## authorization

### General authorization exception

Error Code: MQE0002
## configuration

### General configuration exception

Error Code: MQE0003
### General configuration is unrecognized

Error Code: MQE0000
## parse

### General parse exception

Error Code: MQE0004
## processing

### General processing exception

Error Code: MQE0005
# HL7

Location: HL7
# Message Header

Location: MSH
## accept ack type

HL7 Field: MSH-15
Codest Type: Acknowledgement Type
### Message Header accept ack type is missing

Error Code: MQE0006
## app ack type

HL7 Field: MSH-16
Codest Type: Acknowledgement Type
### Message Header app ack type is missing

Error Code: MQE0410
## message control id

HL7 Field: MSH-10
### Message Header message control id is missing

Error Code: MQE0014
## message date

HL7 Field: MSH-7
### Message Header message date is in future

Error Code: MQE0015
### Message Header message date is invalid

Error Code: MQE0016
### Message Header message date is missing

Error Code: MQE0017
### Message Header message date is not precise

Error Code: MQE0526
### Message Header message date is missing timezone

Error Code: MQE0527
### Message Header message date is an unexpected format

Error Code: MQE0531
## message profile id

HL7 Field: MSH-21
### Message Header message profile id is missing

Error Code: MQE0439
## message trigger

HL7 Field: MSH-9.2
### Message Header message trigger is missing

Error Code: MQE0018
## message type

HL7 Field: MSH-9.1
### Message Header message type is missing

Error Code: MQE0020
## processing id

HL7 Field: MSH-11
### Message Header processing id is missing

Error Code: MQE0023
## receiving application

HL7 Field: MSH-5
### Message Header receiving application is missing

Error Code: MQE0030
## receiving facility

HL7 Field: MSH-6
### Message Header receiving facility is missing

Error Code: MQE0032
## sending application

HL7 Field: MSH-3
### Message Header sending application is missing

Error Code: MQE0035
## sending facility

HL7 Field: MSH-4
### Message Header sending facility is missing

Error Code: MQE0037
## version

HL7 Field: MSH-12
### Message Header version is missing

Error Code: MQE0038
### Message Header version is unrecognized

Error Code: MQE0039
### Message Header version is invalid

Error Code: MQE0523
## sending responsible organization

HL7 Field: MSH-22
### Message Header sending responsible organization is missing

Error Code: MQE0556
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
### Next-of-kin address is different from patient address

Error Code: MQE0056
### Next-of-kin address is missing

Error Code: MQE0057
## address city

HL7 Field: NK1-4.3
### Next-of-kin address city is invalid

Error Code: MQE0058
### Next-of-kin address city is missing

Error Code: MQE0059
## address country

HL7 Field: NK1-4.6
### Next-of-kin address country is deprecated

Error Code: MQE0060
### Next-of-kin address country is ignored

Error Code: MQE0061
### Next-of-kin address country is invalid

Error Code: MQE0062
### Next-of-kin address country is missing

Error Code: MQE0063
### Next-of-kin address country is unrecognized

Error Code: MQE0064
## address county

HL7 Field: NK1-4.9
### Next-of-kin address county is deprecated

Error Code: MQE0065
### Next-of-kin address county is ignored

Error Code: MQE0066
### Next-of-kin address county is invalid

Error Code: MQE0067
### Next-of-kin address county is missing

Error Code: MQE0068
### Next-of-kin address county is unrecognized

Error Code: MQE0069
## address state

HL7 Field: NK1-4.4
### Next-of-kin address state is deprecated

Error Code: MQE0070
### Next-of-kin address state is ignored

Error Code: MQE0071
### Next-of-kin address state is invalid

Error Code: MQE0072
### Next-of-kin address state is missing

Error Code: MQE0073
### Next-of-kin address state is unrecognized

Error Code: MQE0074
## address street

HL7 Field: NK1-4.1
### Next-of-kin address street is missing

Error Code: MQE0075
## address street2

HL7 Field: NK1-4.2
### Next-of-kin address street2 is missing

Error Code: MQE0076
## address type

HL7 Field: NK1-4.7
Codest Type: Address Type
### Next-of-kin address type is deprecated

Error Code: MQE0395
### Next-of-kin address type is ignored

Error Code: MQE0396
### Next-of-kin address type is invalid

Error Code: MQE0397
### Next-of-kin address type is missing

Error Code: MQE0398
### Next-of-kin address type is unrecognized

Error Code: MQE0399
### Next-of-kin address type is valued bad address

Error Code: MQE0522
## address zip

HL7 Field: NK1-4.5
### Next-of-kin address zip is invalid

Error Code: MQE0077
### Next-of-kin address zip is missing

Error Code: MQE0078
## name

HL7 Field: NK1-2
### Next-of-kin name is missing

Error Code: MQE0079
## name first

HL7 Field: NK1-2.1
### Next-of-kin name first is missing

Error Code: MQE0080
## name last

HL7 Field: NK1-2.2
### Next-of-kin name last is missing

Error Code: MQE0081
## phone number

HL7 Field: NK1-5
### Next-of-kin phone number is incomplete

Error Code: MQE0082
### Next-of-kin phone number is invalid

Error Code: MQE0083
### Next-of-kin phone number is missing

Error Code: MQE0084
## relationship

HL7 Field: NK1-3
Codest Type: Person Relationship
### Next-of-kin relationship is deprecated

Error Code: MQE0085
### Next-of-kin relationship is ignored

Error Code: MQE0086
### Next-of-kin relationship is invalid

Error Code: MQE0087
### Next-of-kin relationship is missing

Error Code: MQE0088
### Next-of-kin relationship is not responsible party

Error Code: MQE0089
### Next-of-kin relationship is unexpected

Error Code: MQE0485
### Next-of-kin relationship is unrecognized

Error Code: MQE0090
## SSN

HL7 Field: NK1-33
### Next-of-kin SSN is missing

Error Code: MQE0091
# Observation

Location: OBX
## value type

HL7 Field: OBX-2
Codest Type: HL7 Value Type
### Observation value type is deprecated

Error Code: MQE0470
### Observation value type is ignored

Error Code: MQE0471
### Observation value type is invalid

Error Code: MQE0472
### Observation value type is missing

Error Code: MQE0473
### Observation value type is unrecognized

Error Code: MQE0474
## identifier code

HL7 Field: OBX-3
Codest Type: Observation Identifier
### Observation identifier code is deprecated

Error Code: MQE0475
### Observation identifier code is ignored

Error Code: MQE0476
### Observation identifier code is invalid

Error Code: MQE0477
### Observation identifier code is missing

Error Code: MQE0478
### Observation identifier code is unrecognized

Error Code: MQE0479
## value

HL7 Field: OBX
### Observation value is missing

Error Code: MQE0532
### Observation value is missing

Error Code: MQE0480
## date time of observation

HL7 Field: OBX-14
### Observation date time of observation is missing

Error Code: MQE0481
### Observation date time of observation is invalid

Error Code: MQE0482
# Patient

Location: PID
## address

HL7 Field: PID-11
### Patient address is missing

Error Code: MQE0092
## address city

HL7 Field: PID-11.3
### Patient address city is invalid

Error Code: MQE0093
### Patient address city is missing

Error Code: MQE0094
## address country

HL7 Field: PID-11.6
### Patient address country is deprecated

Error Code: MQE0095
### Patient address country is ignored

Error Code: MQE0096
### Patient address country is invalid

Error Code: MQE0097
### Patient address country is missing

Error Code: MQE0098
### Patient address country is unrecognized

Error Code: MQE0099
## address county

HL7 Field: PID-11.9
### Patient address county is deprecated

Error Code: MQE0100
### Patient address county is ignored

Error Code: MQE0101
### Patient address county is invalid

Error Code: MQE0102
### Patient address county is missing

Error Code: MQE0103
### Patient address county is unrecognized

Error Code: MQE0104
## address state

HL7 Field: PID-11.4
### Patient address state is deprecated

Error Code: MQE0105
### Patient address state is ignored

Error Code: MQE0106
### Patient address state is invalid

Error Code: MQE0107
### Patient address state is missing

Error Code: MQE0108
### Patient address state is unrecognized

Error Code: MQE0109
## address street

HL7 Field: PID-11.1
### Patient address street is missing

Error Code: MQE0110
## address street2

HL7 Field: PID-11.2
### Patient address street2 is missing

Error Code: MQE0111
## address type

HL7 Field: PID-11.7
Codest Type: Address Type
### Patient address type is missing

Error Code: MQE0451
### Patient address type is deprecated

Error Code: MQE0517
### Patient address type is ignored

Error Code: MQE0518
### Patient address type is invalid

Error Code: MQE0519
### Patient address type is unrecognized

Error Code: MQE0520
### Patient address type is valued bad address

Error Code: MQE0521
## address zip

HL7 Field: PID-11.5
### Patient address zip is invalid

Error Code: MQE0112
### Patient address zip is missing

Error Code: MQE0113
## alias

HL7 Field: PID-5
### Patient alias is missing

Error Code: MQE0114
## birth date

HL7 Field: PID-7
### Patient birth date is after submission

Error Code: MQE0115
### Patient birth date is in future

Error Code: MQE0116
### Patient birth date is invalid

Error Code: MQE0117
### Patient birth date is missing

Error Code: MQE0118
### Patient birth date is underage

Error Code: MQE0119
### Patient birth date is very long ago

Error Code: MQE0120
## birth indicator

HL7 Field: PID-24
### Patient birth indicator is invalid

Error Code: MQE0121
### Patient birth indicator is missing

Error Code: MQE0122
## birth order

HL7 Field: PID-25
Codest Type: Birth Order
### Patient birth order is invalid

Error Code: MQE0123
### Patient birth order is missing

Error Code: MQE0124
### Patient birth order is missing and multiple birth indicated

Error Code: MQE0125
## birth place

HL7 Field: PID-23
### Patient birth place is missing

Error Code: MQE0126
## birth registry id

HL7 Field: PID-3
### Patient birth registry id is invalid

Error Code: MQE0127
### Patient birth registry id is missing

Error Code: MQE0128
## class

HL7 Field: PV1-2
Codest Type: Patient Class
### Patient class is deprecated

Error Code: MQE0374
### Patient class is ignored

Error Code: MQE0375
### Patient class is invalid

Error Code: MQE0376
### Patient class is missing

Error Code: MQE0377
### Patient class is unrecognized

Error Code: MQE0378
## death date

HL7 Field: PID-29
### Patient death date is before birth

Error Code: MQE0129
### Patient death date is in future

Error Code: MQE0130
### Patient death date is invalid

Error Code: MQE0131
### Patient death date is missing

Error Code: MQE0132
## death indicator

HL7 Field: PID-30
### Patient death indicator is inconsistent

Error Code: MQE0133
### Patient death indicator is missing

Error Code: MQE0134
## ethnicity

HL7 Field: PID-22
Codest Type: Patient Ethnicity
### Patient ethnicity is deprecated

Error Code: MQE0135
### Patient ethnicity is ignored

Error Code: MQE0136
### Patient ethnicity is invalid

Error Code: MQE0137
### Patient ethnicity is missing

Error Code: MQE0138
### Patient ethnicity is unrecognized

Error Code: MQE0139
## gender

HL7 Field: PID-8
Codest Type: Patient Sex
### Patient gender is deprecated

Error Code: MQE0143
### Patient gender is ignored

Error Code: MQE0144
### Patient gender is invalid

Error Code: MQE0145
### Patient gender is missing

Error Code: MQE0146
### Patient gender is unrecognized

Error Code: MQE0147
## guardian address

HL7 Field: NK1-4
### Patient guardian address is missing

Error Code: MQE0148
## guardian address city

HL7 Field: NK1-4.3
### Patient guardian address city is missing

Error Code: MQE0149
## guardian address state

HL7 Field: NK1-4.4
### Patient guardian address state is missing

Error Code: MQE0150
## guardian address street

HL7 Field: NK1-4.1
### Patient guardian address street is missing

Error Code: MQE0151
## guardian address zip

HL7 Field: NK1-4.5
### Patient guardian address zip is missing

Error Code: MQE0152
## guardian name

HL7 Field: NK1-2
### Patient guardian name is missing

Error Code: MQE0155
### Patient guardian name is same as underage patient

Error Code: MQE0156
## guardian name first

HL7 Field: NK1-2.2
### Patient guardian name first is missing

Error Code: MQE0153
## guardian name last

HL7 Field: NK1-2.1
### Patient guardian name last is missing

Error Code: MQE0154
## guardian responsible party

HL7 Field: NK1
### Patient guardian responsible party is missing

Error Code: MQE0157
## guardian phone

HL7 Field: NK1-5
### Patient guardian phone is missing

Error Code: MQE0158
## guardian relationship

HL7 Field: NK1-3
### Patient guardian relationship is missing

Error Code: MQE0159
## immunization registry status

HL7 Field: PD1-16
### Patient immunization registry status is deprecated

Error Code: MQE0160
### Patient immunization registry status is ignored

Error Code: MQE0161
### Patient immunization registry status is invalid

Error Code: MQE0162
### Patient immunization registry status is missing

Error Code: MQE0163
### Patient immunization registry status is unrecognized

Error Code: MQE0164
## Medicaid number

HL7 Field: PID-3
### Patient Medicaid number is invalid

Error Code: MQE0167
### Patient Medicaid number is missing

Error Code: MQE0168
## middle name

HL7 Field: PID-5.3
### Patient middle name is missing

Error Code: MQE0169
### Patient middle name is invalid

Error Code: MQE0546
### Patient middle name may be initial

Error Code: MQE0170
### Patient middle name is invalid

Error Code: MQE0528
### Patient middle name is missing

Error Code: MQE0529
## mother's maiden name

HL7 Field: PID-6.1
### Patient mother's maiden name is missing

Error Code: MQE0171
### Patient mother's maiden name is invalid

Error Code: MQE0547
### Patient mother's maiden name has junk name

Error Code: MQE0548
### Patient mother's maiden name has invalid prefixes

Error Code: MQE0549
### Patient mother's maiden name is too short

Error Code: MQE0550
## name

HL7 Field: PID-5
### Patient name may be temporary newborn name

Error Code: MQE0172
### Patient name may be test name

Error Code: MQE0551
### Patient name has junk name

Error Code: MQE0173
## name first

HL7 Field: PID-5.2
### Patient name first is invalid

Error Code: MQE0140
### Patient name first is missing

Error Code: MQE0141
### Patient name first may include middle initial

Error Code: MQE0142
## name last

HL7 Field: PID-5.1
### Patient name last is invalid

Error Code: MQE0165
### Patient name last is missing

Error Code: MQE0166
## name type code

HL7 Field: PID-5.7
Codest Type: Person Name Type
### Patient name type code is deprecated

Error Code: MQE0405
### Patient name type code is ignored

Error Code: MQE0406
### Patient name type code is invalid

Error Code: MQE0407
### Patient name type code is missing

Error Code: MQE0408
### Patient name type code is unrecognized

Error Code: MQE0409
### Patient name type code is not valued legal

Error Code: MQE0516
## phone

HL7 Field: PID-13
### Patient phone is incomplete

Error Code: MQE0174
### Patient phone is invalid

Error Code: MQE0175
### Patient phone is missing

Error Code: MQE0176
## phone tel use code

HL7 Field: PID-13.2
Codest Type: Telecommunication Use
### Patient phone tel use code is deprecated

Error Code: MQE0453
### Patient phone tel use code is ignored

Error Code: MQE0454
### Patient phone tel use code is invalid

Error Code: MQE0455
### Patient phone tel use code is missing

Error Code: MQE0456
### Patient phone tel use code is unrecognized

Error Code: MQE0457
## phone tel equip code

HL7 Field: PID-13.3
Codest Type: Telecommunication Equipment
### Patient phone tel equip code is deprecated

Error Code: MQE0458
### Patient phone tel equip code is ignored

Error Code: MQE0459
### Patient phone tel equip code is invalid

Error Code: MQE0460
### Patient phone tel equip code is missing

Error Code: MQE0461
### Patient phone tel equip code is unrecognized

Error Code: MQE0462
## primary facility id

HL7 Field: PD1-3.3
### Patient primary facility id is deprecated

Error Code: MQE0177
### Patient primary facility id is ignored

Error Code: MQE0178
### Patient primary facility id is invalid

Error Code: MQE0179
### Patient primary facility id is missing

Error Code: MQE0180
### Patient primary facility id is unrecognized

Error Code: MQE0181
## primary facility name

HL7 Field: PD1-3.1
### Patient primary facility name is missing

Error Code: MQE0182
## primary language

HL7 Field: PID-15
Codest Type: Person Language
### Patient primary language is deprecated

Error Code: MQE0183
### Patient primary language is ignored

Error Code: MQE0184
### Patient primary language is invalid

Error Code: MQE0185
### Patient primary language is missing

Error Code: MQE0186
### Patient primary language is unrecognized

Error Code: MQE0187
## primary physician id

HL7 Field: PD1-4.1
Codest Type: Physician Number
### Patient primary physician id is deprecated

Error Code: MQE0188
### Patient primary physician id is ignored

Error Code: MQE0189
### Patient primary physician id is invalid

Error Code: MQE0190
### Patient primary physician id is missing

Error Code: MQE0191
### Patient primary physician id is unrecognized

Error Code: MQE0192
## primary physician name

HL7 Field: PD1-4.2
### Patient primary physician name is missing

Error Code: MQE0193
## protection indicator

HL7 Field: PD1-12
Codest Type: Patient Protection
### Patient protection indicator is deprecated

Error Code: MQE0194
### Patient protection indicator is ignored

Error Code: MQE0195
### Patient protection indicator is invalid

Error Code: MQE0196
### Patient protection indicator is missing

Error Code: MQE0197
### Patient protection indicator is unrecognized

Error Code: MQE0198
### Patient protection indicator is valued as no

Error Code: MQE0199
### Patient protection indicator is valued as yes

Error Code: MQE0200
## publicity code

HL7 Field: PD1-11
Codest Type: Patient Publicity
### Patient publicity code is deprecated

Error Code: MQE0201
### Patient publicity code is ignored

Error Code: MQE0202
### Patient publicity code is invalid

Error Code: MQE0203
### Patient publicity code is missing

Error Code: MQE0204
### Patient publicity code is unrecognized

Error Code: MQE0205
## race

HL7 Field: PID-10
Codest Type: Patient Race
### Patient race is deprecated

Error Code: MQE0206
### Patient race is ignored

Error Code: MQE0207
### Patient race is invalid

Error Code: MQE0208
### Patient race is missing

Error Code: MQE0209
### Patient race is unrecognized

Error Code: MQE0210
## registry id

HL7 Field: PID-3
### Patient registry id is missing

Error Code: MQE0211
### Patient registry id is unrecognized

Error Code: MQE0212
## registry status

HL7 Field: PD1-16
### Patient registry status is deprecated

Error Code: MQE0213
### Patient registry status is ignored

Error Code: MQE0214
### Patient registry status is invalid

Error Code: MQE0215
### Patient registry status is missing

Error Code: MQE0216
### Patient registry status is unrecognized

Error Code: MQE0217
## SSN

HL7 Field: PID-3
### Patient SSN is invalid

Error Code: MQE0218
### Patient SSN is missing

Error Code: MQE0219
## submitter id

HL7 Field: PID-3
### Patient submitter id is missing

Error Code: MQE0220
## submitter id authority

HL7 Field: PID-3.4
### Patient submitter id authority is missing

Error Code: MQE0393
## submitter id type code

HL7 Field: PID-3.5
### Patient submitter id type code is missing

Error Code: MQE0394
### Patient submitter id type code is deprecated

Error Code: MQE0512
### Patient submitter id type code is invalid

Error Code: MQE0513
### Patient submitter id type code is unrecognized

Error Code: MQE0514
### Patient submitter id type code is ignored

Error Code: MQE0515
## system creation date

### Patient system creation date is missing

Error Code: MQE0530
### Patient system creation date is in future

Error Code: MQE0552
### Patient system creation date is before birth

Error Code: MQE0533
## VFC effective date

HL7 Field: PV1-20.2
### Patient VFC effective date is before birth

Error Code: MQE0221
### Patient VFC effective date is in future

Error Code: MQE0222
### Patient VFC effective date is invalid

Error Code: MQE0223
### Patient VFC effective date is missing

Error Code: MQE0224
## VFC status

HL7 Field: PV1-20.1
Codest Type: Financial Status Code
### Patient VFC status is deprecated

Error Code: MQE0225
### Patient VFC status is ignored

Error Code: MQE0226
### Patient VFC status is invalid

Error Code: MQE0227
### Patient VFC status is missing

Error Code: MQE0228
### Patient VFC status is unrecognized

Error Code: MQE0229
## WIC id

HL7 Field: PID-3
### Patient WIC id is invalid

Error Code: MQE0230
### Patient WIC id is missing

Error Code: MQE0231
## object

### Patient object is missing

Error Code: MQE0545
# Vaccination

Location: VAC
## action code

HL7 Field: RXA-21
Codest Type: Vaccination Action Code
### Vaccination action code is deprecated

Error Code: MQE0232
### Vaccination action code is ignored

Error Code: MQE0233
### Vaccination action code is invalid

Error Code: MQE0234
### Vaccination action code is missing

Error Code: MQE0235
### Vaccination action code is unrecognized

Error Code: MQE0236
### Vaccination action code is valued as add

Error Code: MQE0237
### Vaccination action code is valued as add or update

Error Code: MQE0238
### Vaccination action code is valued as delete

Error Code: MQE0239
### Vaccination action code is valued as update

Error Code: MQE0240
## admin code

HL7 Field: RXA-5
Codest Type: Vaccination CVX Code
### Vaccination admin code is deprecated

Error Code: MQE0241
### Vaccination admin code is ignored

Error Code: MQE0242
### Vaccination admin code is invalid

Error Code: MQE0243
### Vaccination admin code is invalid for date administered

Error Code: MQE0491
### Vaccination admin code is missing

Error Code: MQE0244
### Vaccination admin code is not specific

Error Code: MQE0245
### Vaccination admin code is not vaccine

Error Code: MQE0246
### Vaccination admin code is unexpected for date administered

Error Code: MQE0490
### Vaccination admin code is unrecognized

Error Code: MQE0247
### Vaccination admin code is valued as not administered

Error Code: MQE0248
### Vaccination admin code is valued as unknown

Error Code: MQE0249
### Vaccination admin code may be variation of previously reported codes

Error Code: MQE0250
### Vaccination admin code is valued as foreign

Error Code: MQE0268
### Vaccination admin code is valued as foreign

Error Code: MQE0553
## admin code table

HL7 Field: RXA-5
### Vaccination admin code table is missing

Error Code: MQE0483
### Vaccination admin code table is invalid

Error Code: MQE0484
## admin date

HL7 Field: RXA-3
### Vaccination admin date is after lot expiration date

Error Code: MQE0251
### Vaccination admin date is after message submitted

Error Code: MQE0252
### Vaccination admin date is after patient death date

Error Code: MQE0253
### Vaccination admin date is after system entry date

Error Code: MQE0254
### Vaccination admin date is before birth

Error Code: MQE0255
### Vaccination admin date is before or after expected vaccine usage range

Error Code: MQE0256
### Vaccination admin date is before or after licensed vaccine range

Error Code: MQE0257
### Vaccination admin date is before or after when expected for patient age

Error Code: MQE0258
### Vaccination admin date is before or after when valid for patient age

Error Code: MQE0259
### Vaccination admin date is invalid

Error Code: MQE0260
### Vaccination admin date is missing

Error Code: MQE0261
### Vaccination admin date is on 15th day of month

Error Code: MQE0262
### Vaccination admin date is on first day of month

Error Code: MQE0263
### Vaccination admin date is on last day of month

Error Code: MQE0264
### Vaccination admin date is reported late

Error Code: MQE0265
## admin date end

HL7 Field: RXA-3
### Vaccination admin date end is different from start date

Error Code: MQE0266
### Vaccination admin date end is missing

Error Code: MQE0267
## administered amount

HL7 Field: RXA-6
### Vaccination administered amount is invalid

Error Code: MQE0555
### Vaccination administered amount is missing

Error Code: MQE0554
### Vaccination administered amount is valued as zero

Error Code: MQE0270
### Vaccination administered amount is valued as unknown

Error Code: MQE0271
## administered unit

HL7 Field: RXA-7
Codest Type: Administration Unit
### Vaccination administered unit is deprecated

Error Code: MQE0447
### Vaccination administered unit is ignored

Error Code: MQE0448
### Vaccination administered unit is invalid

Error Code: MQE0449
### Vaccination administered unit is missing

Error Code: MQE0272
### Vaccination administered unit is unrecognized

Error Code: MQE0450
## body route

HL7 Field: RXR-1
Codest Type: Body Route
### Vaccination body route is deprecated

Error Code: MQE0273
### Vaccination body route is ignored

Error Code: MQE0274
### Vaccination body route is invalid

Error Code: MQE0275
### Vaccination body route is invalid for vaccine indicated

Error Code: MQE0276
### Vaccination body route is missing

Error Code: MQE0277
### Vaccination body route is unrecognized

Error Code: MQE0278
## body site

HL7 Field: RXR-2
Codest Type: Body Site
### Vaccination body site is deprecated

Error Code: MQE0279
### Vaccination body site is ignored

Error Code: MQE0280
### Vaccination body site is invalid

Error Code: MQE0281
### Vaccination body site is invalid for vaccine indicated

Error Code: MQE0282
### Vaccination body site is missing

Error Code: MQE0283
### Vaccination body site is unrecognized

Error Code: MQE0284
## completion status

HL7 Field: RXA-20
Codest Type: Vaccination Completion
### Vaccination completion status is deprecated

Error Code: MQE0285
### Vaccination completion status is ignored

Error Code: MQE0286
### Vaccination completion status is invalid

Error Code: MQE0287
### Vaccination completion status is missing

Error Code: MQE0288
### Vaccination completion status is unrecognized

Error Code: MQE0289
### Vaccination completion status is valued as completed

Error Code: MQE0290
### Vaccination completion status is valued as not administered

Error Code: MQE0291
### Vaccination completion status is valued as partially administered

Error Code: MQE0292
### Vaccination completion status is valued as refused

Error Code: MQE0293
## confidentiality code

HL7 Field: ORC-28
Codest Type: Vaccination Confidentiality
### Vaccination confidentiality code is deprecated

Error Code: MQE0294
### Vaccination confidentiality code is ignored

Error Code: MQE0295
### Vaccination confidentiality code is invalid

Error Code: MQE0296
### Vaccination confidentiality code is missing

Error Code: MQE0297
### Vaccination confidentiality code is unrecognized

Error Code: MQE0298
### Vaccination confidentiality code is valued as restricted

Error Code: MQE0299
## CPT code

HL7 Field: RXA-5
Codest Type: Vaccination CPT Code
### Vaccination CPT code is deprecated

Error Code: MQE0300
### Vaccination CPT code is ignored

Error Code: MQE0301
### Vaccination CPT code is invalid

Error Code: MQE0302
### Vaccination CPT code is invalid for date administered

Error Code: MQE0489
### Vaccination CPT code is missing

Error Code: MQE0303
### Vaccination CPT code is unexpected for date administered

Error Code: MQE0488
### Vaccination CPT code is unrecognized

Error Code: MQE0304
## CVX code

HL7 Field: RXA-5
Codest Type: Vaccination CVX Code
### Vaccination CVX code is deprecated

Error Code: MQE0305
### Vaccination CVX code is ignored

Error Code: MQE0306
### Vaccination CVX code is invalid

Error Code: MQE0307
### Vaccination CVX code is invalid for date administered

Error Code: MQE0487
### Vaccination CVX code is missing

Error Code: MQE0308
### Vaccination CVX code is unexpected for date administered

Error Code: MQE0486
### Vaccination CVX code is unrecognized

Error Code: MQE0309
## CVX code and CPT code

HL7 Field: RXA-5
### Vaccination CVX code and CPT code are inconsistent

Error Code: MQE0310
## facility id

HL7 Field: RXA-11.4
### Vaccination facility id is deprecated

Error Code: MQE0311
### Vaccination facility id is ignored

Error Code: MQE0312
### Vaccination facility id is invalid

Error Code: MQE0313
### Vaccination facility id is missing

Error Code: MQE0314
### Vaccination facility id is unrecognized

Error Code: MQE0315
## facility name

HL7 Field: RXA-11.4
### Vaccination facility name is missing

Error Code: MQE0316
## filler order number

HL7 Field: ORC-3
### Vaccination filler order number is deprecated

Error Code: MQE0379
### Vaccination filler order number is ignored

Error Code: MQE0380
### Vaccination filler order number is invalid

Error Code: MQE0381
### Vaccination filler order number is missing

Error Code: MQE0382
### Vaccination filler order number is unrecognized

Error Code: MQE0383
## financial eligibility code

HL7 Field: OBX-5
Codest Type: Financial Status Code
### Vaccination financial eligibility code is deprecated

Error Code: MQE0465
### Vaccination financial eligibility code is ignored

Error Code: MQE0466
### Vaccination financial eligibility code is invalid

Error Code: MQE0467
### Vaccination financial eligibility code is missing

Error Code: MQE0468
### Vaccination financial eligibility code is unrecognized

Error Code: MQE0469
## given by

HL7 Field: RXA-10
### Vaccination given by is deprecated

Error Code: MQE0317
### Vaccination given by is ignored

Error Code: MQE0318
### Vaccination given by is invalid

Error Code: MQE0319
### Vaccination given by is missing

Error Code: MQE0320
### Vaccination given by is unrecognized

Error Code: MQE0321
## id

HL7 Field: ORC-3
### Vaccination id is missing

Error Code: MQE0322
## id of receiver

HL7 Field: ORC-2
### Vaccination id of receiver is missing

Error Code: MQE0323
### Vaccination id of receiver is unrecognized

Error Code: MQE0324
## id of sender

HL7 Field: ORC-3
### Vaccination id of sender is missing

Error Code: MQE0325
### Vaccination id of sender is unrecognized

Error Code: MQE0326
## information source

HL7 Field: RXA-9
Codest Type: Vaccination Information Source
### Vaccination information source is administered but appears to historical

Error Code: MQE0327
### Vaccination information source is deprecated

Error Code: MQE0328
### Vaccination information source is historical but appears to be administered

Error Code: MQE0329
### Vaccination information source is ignored

Error Code: MQE0330
### Vaccination information source is invalid

Error Code: MQE0331
### Vaccination information source is missing

Error Code: MQE0332
### Vaccination information source is unrecognized

Error Code: MQE0333
### Vaccination information source is valued as administered

Error Code: MQE0334
### Vaccination information source is valued as historical

Error Code: MQE0335
## VIS

HL7 Field: RXA-9
### Vaccination VIS is missing

Error Code: MQE0542
### Vaccination VIS is unrecognized

Error Code: MQE0543
## VIS Version Date

### Vaccination VIS Version Date is invalid

Error Code: MQE0503
### Vaccination VIS Version Date is missing

Error Code: MQE0504
### Vaccination VIS Version Date is unrecognized

Error Code: MQE0505
### Vaccination VIS Version Date is in future

Error Code: MQE0506
## VIS Delivery Date

### Vaccination VIS Delivery Date is invalid

Error Code: MQE0507
### Vaccination VIS Delivery Date is missing

Error Code: MQE0508
### Vaccination VIS Delivery Date is not admin date

Error Code: MQE0509
### Vaccination VIS Delivery Date is before version date

Error Code: MQE0510
### Vaccination VIS Delivery Date is after admin date

Error Code: MQE0511
## VIS document type

### Vaccination VIS document type is deprecated

Error Code: MQE0496
### Vaccination VIS document type is ignored

Error Code: MQE0497
### Vaccination VIS document type is incorrect

Error Code: MQE0498
### Vaccination VIS document type is invalid

Error Code: MQE0499
### Vaccination VIS document type is missing

Error Code: MQE0500
### Vaccination VIS document type is unrecognized

Error Code: MQE0501
### Vaccination VIS document type is out-of-date

Error Code: MQE0502
## VIS published date

### Vaccination VIS published date is missing

Error Code: MQE0534
### Vaccination VIS published date is unrecognized

Error Code: MQE0535
### Vaccination VIS published date is in future

Error Code: MQE0536
### Vaccination VIS published date is invalid

Error Code: MQE0544
## VIS presented date

### Vaccination VIS presented date is invalid

Error Code: MQE0537
### Vaccination VIS presented date is missing

Error Code: MQE0538
### Vaccination VIS presented date is not admin date

Error Code: MQE0539
### Vaccination VIS presented date is before published date

Error Code: MQE0540
### Vaccination VIS presented date is after admin date

Error Code: MQE0541
## lot expiration date

HL7 Field: RXA-16
### Vaccination lot expiration date is invalid

Error Code: MQE0336
### Vaccination lot expiration date is missing

Error Code: MQE0337
## lot number

HL7 Field: RXA-15
### Vaccination lot number is invalid

Error Code: MQE0338
### Vaccination lot number is missing

Error Code: MQE0339
## manufacturer code

HL7 Field: RXA-17
Codest Type: Vaccination Manufacturer Code
### Vaccination manufacturer code is deprecated

Error Code: MQE0340
### Vaccination manufacturer code is ignored

Error Code: MQE0341
### Vaccination manufacturer code is invalid

Error Code: MQE0342
### Vaccination manufacturer code is invalid for date administered

Error Code: MQE0495
### Vaccination manufacturer code is missing

Error Code: MQE0343
### Vaccination manufacturer code is unexpected for date administered

Error Code: MQE0494
### Vaccination manufacturer code is unrecognized

Error Code: MQE0344
## order control code

HL7 Field: ORC-1
### Vaccination order control code is deprecated

Error Code: MQE0373
### Vaccination order control code is ignored

Error Code: MQE0369
### Vaccination order control code is invalid

Error Code: MQE0370
### Vaccination order control code is missing

Error Code: MQE0371
### Vaccination order control code is unrecognized

Error Code: MQE0372
## order facility id

HL7 Field: ORC-21
### Vaccination order facility id is deprecated

Error Code: MQE0442
### Vaccination order facility id is ignored

Error Code: MQE0443
### Vaccination order facility id is invalid

Error Code: MQE0444
### Vaccination order facility id is missing

Error Code: MQE0445
### Vaccination order facility id is unrecognized

Error Code: MQE0446
## order facility name

HL7 Field: ORC-21
### Vaccination order facility name is missing

Error Code: MQE0441
## ordered by

HL7 Field: XCN-12
### Vaccination ordered by is deprecated

Error Code: MQE0345
### Vaccination ordered by is ignored

Error Code: MQE0346
### Vaccination ordered by is invalid

Error Code: MQE0347
### Vaccination ordered by is missing

Error Code: MQE0348
### Vaccination ordered by is unrecognized

Error Code: MQE0349
## placer order number

HL7 Field: ORC-2
### Vaccination placer order number is deprecated

Error Code: MQE0384
### Vaccination placer order number is ignored

Error Code: MQE0385
### Vaccination placer order number is invalid

Error Code: MQE0386
### Vaccination placer order number is missing

Error Code: MQE0387
### Vaccination placer order number is unrecognized

Error Code: MQE0388
## product

HL7 Field: RXA-5
Codest Type: Vaccine Product
### Vaccination product is deprecated

Error Code: MQE0350
### Vaccination product is invalid

Error Code: MQE0351
### Vaccination product is invalid for date administered

Error Code: MQE0493
### Vaccination product is missing

Error Code: MQE0352
### Vaccination product is unexpected for date administered

Error Code: MQE0492
### Vaccination product is unrecognized

Error Code: MQE0353
## recorded by

HL7 Field: ORC-10
### Vaccination recorded by is deprecated

Error Code: MQE0354
### Vaccination recorded by is ignored

Error Code: MQE0355
### Vaccination recorded by is invalid

Error Code: MQE0356
### Vaccination recorded by is missing

Error Code: MQE0357
### Vaccination recorded by is unrecognized

Error Code: MQE0358
## refusal reason

HL7 Field: RXA-18
Codest Type: Vaccination Refusal
### Vaccination refusal reason conflicts completion status

Error Code: MQE0359
### Vaccination refusal reason is deprecated

Error Code: MQE0360
### Vaccination refusal reason is ignored

Error Code: MQE0361
### Vaccination refusal reason is invalid

Error Code: MQE0362
### Vaccination refusal reason is missing

Error Code: MQE0363
### Vaccination refusal reason is unrecognized

Error Code: MQE0364
## system entry time

HL7 Field: RXA-22
### Vaccination system entry time is in future

Error Code: MQE0365
### Vaccination system entry time is invalid

Error Code: MQE0366
### Vaccination system entry time is missing

Error Code: MQE0367
