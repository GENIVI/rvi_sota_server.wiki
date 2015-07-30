# Potential Security Threats

| ID          | Label                                                 | STRIDE Attribute       | Assets                                                                         | Interactions                               | Attack potential vector                 | Attack potential rating | Damage potential vector | Damage potential rating | Risk | Diagram                               |
|-------------|-------------------------------------------------------|------------------------|--------------------------------------------------------------------------------|--------------------------------------------|-----------------------------------------|-------------------------|-------------------------|-------------------------|------|---------------------------------------|
| +++         | +++++++++++++++++++++++                               |                        | +++++++++++++++++++                                                            | +++++++++++++++++++++++++++++              | +++++++++++++++++++++++++++++++         | +++++                   | ++++++++++++++++++      | +++++                   | +++  | +++++++++++++++++++++++++++++++++++++ |
| <a name="t01_row">[T01](#t01)</a> | Spoofing of Admin UI                                  | Spoofing               | Client credentials                                                             | Anyone -&gt; Web API                       | exp:pro acc:unl tim:day equ:std kno:pub | 4                       | fin:xxx ope:xxx saf:xxx | 0                       | 0    | Level 0 - Context Diagram             |
| [T02](#t02) | Node sniffing                                         | Information Disclosure | Client credentials                                                             | Anyone -&gt; Web API                       | exp:exp acc:unl tim:wee equ:std kno:pub | 11                      | fin:xxx ope:xxx saf:xxx | 0                       | 0    | Level 0 - Context Diagram             |
| [T03](#t03) | Invalid package configuration injection               | Tampering              | Vehicle installed software state                                               | Admin UI -&gt; Web API                     |                                         | 0                       |                         | 0                       | 0    | Level 0 - Context Diagram             |
| [T04](#t04) | Repudiation of vehicle SW configuration               | Repudiation            | Vehicle installed software state                                               | Admin UI -&gt; Web API                     |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T05](#t05) | Denial of Service attack                              | Denial of service      | Quality of Service                                                             | Anyone -&gt; Web API                       |                                         | 0                       |                         | 0                       | 0    | Level 0 - Context Diagram             |
| [T06](#t06) | Brute force password cracking                         | Elevation of Privilege | Acces to vehicle data, vehicle installed software state                        | Admin UI -&gt; Web API                     |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T07](#t07) | Spoofing of External Resolver                         | Spoofing               | Vehicle installed software state                                               | External Resolver -&gt; SOTA Server        |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T08](#t08) | Tampering of package dependencies                     | Tampering              | Vehicle installed software state, vehicle software security                    | External Resolver -&gt; SOTA Server        |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T09](#t09) | Information leak of installed packages per VIN        | Information Disclosure | Vehicle installed software state                                               | External Resolver -&gt; SOTA Server        |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T10](#t10) | RVI node spoofing                                     | Spoofing               | Information on vehicle software state                                          | SOTA Server -&gt; RVI Node                 |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T11](#t11) | Retrieving false package installation results         | Tampering              | Package information, software configuration per VIN                            | RVI Node -&gt; SOTA Server                 |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T12](#t12) | Denying the installation of a software package        | Repudiation            | Vehicle software security                                                      | RVI Node -&gt; SOTA Server                 |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T13](#t13) | RVI node sniffing                                     | Information Disclosure | Vehicle installed software state                                               | SOTA Server -&gt; RVI Node                 |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T14](#t14) | Denial of Service attack                              | Denial of service      | Service Availability                                                           | Anyone -&gt; RVI Node                      |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T15](#t15) | Logistics & Provisioning API Spoofing                 | Spoofing               | Vehicle software security                                                      | Logistics & Provisioning -&gt; SOTA Server |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T16](#t16) | Associating a part number with a malicious package    | Tampering              | Vehicle software security                                                      | Logistics & Provisioning -&gt; SOTA Server |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T17](#t17) | VIN, part number, configurations compromise           | Information Disclosure | Corporate data, vehicle software configuration, vehicle software security.     | Logistics & Provisioning -&gt; SOTA Server |                                         |                         |                         |                         | 0    |                                       |
| [T18](#t18) | Charging & Billing API Spoofing                       | Spoofing               | Financial loss                                                                 | Charging & Billing -&gt; SOTA Server       |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T19](#t19) | Associating an update with the wrong cost             | Tampering              | Financial loss                                                                 | Charging & Billing -&gt; SOTA Server       |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T20](#t20) | VIN, configurations, financial information compromise | Information Disclosure | Financial loss                                                                 | Charging & Billing -&gt; SOTA Server       |                                         |                         |                         |                         | 0    | Level 0 - Context Diagram             |
| [T21](#t21) | Spoofing SOTA Core Server                             | Spoofing               | User data, VINs, Package information, Vehicle configurations                   | SOTA Core Server -&gt; MariaDB             |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T22](#t22) | Persistence of false data                             | Tampering              | User data, VINs, Package information, Vehicle configurations                   | Anyone -&gt; MariaDB                       |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T23](#t23) | Compromise of sensitive data                          | Information Disclosure | User data, VINs, Package information, Vehicle configurations                   | Anyone -&gt; MariaDB                       |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T24](#t24) | Denial of Service attack                              | Denial of service      | Service Availability                                                           | Anyone -&gt; MariaDB                       |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T25](#t25) | Getting admin rights                                  | Elevation of Privilege | User data, VINs, Package information, Vehicle configurations, data store state | Anyone -&gt; MariaDB                       |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T26](#t26) | Spoofing Internal Resolver                            | Spoofing               | User data, VINs, Package information, Vehicle configurations                   | Internal Resolver -&gt; MariaDB            |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T27](#t27) | In-vehicle process spoofing                           | Spoofing               | VINs, Package information                                                      | Anyone -&gt; SOTA Client                   |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T28](#t28) | SOTA Client sniffing                                  | Tampering              | VINs, Package information                                                      | In vehicle process -&gt; SOTA Client       |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |
| [T29](#t29) | Denial of Service attack                              | Denial of service      | Service Availability                                                           | Anyone -&gt; SOTA Client                   |                                         |                         |                         |                         | 0    | Level 1 - SOTA Server Context Diagram |

## [T01](#t01_row)

## [T02](#t02)

## [T03](#t03)

## [T04](#t04)

## [T05](#t05)

## [T06](#t06)

## [T07](#t07)

## [T08](#t08)

## [T09](#t09)

## [T10](#t10)

## [T11](#t11)

## [T12](#t12)

## [T13](#t13)

## [T14](#t14)

## [T15](#t15)

## [T16](#t16)

## [T17](#t17)

## [T18](#t18)

## [T19](#t19)

## [T20](#t20)

## [T21](#t21)

## [T22](#t22)

## [T23](#t23)

## [T24](#t24)

## [T25](#t25)

## [T26](#t26)

## [T27](#t27)

## [T28](#t28)

## [T29](#t29)
