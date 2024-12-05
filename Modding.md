> [!IMPORTANT]
> Before you begin, ensure you have [SQLite Browser](https://sqlitebrowser.org/) installed on your computer.

It is possible to change team and player names using a visual database editor such as SQLite Browser.

It allows you to customize the "root save" database, which LIGA Esports Manager uses as the foundation for generating new game saves.

# Creating the Root Save

The first thing to do is to create a copy of the "root save" and place it in the app's `custom` folder.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\databases
cp databases\save_0.db custom\databases\save_0.db
```

# Team Names

Launch SQLite Browser and open up the custom root save that you just created.

Once the database loads, click on the "Browse Data" tab and switch to the "Team" table by using the "Table" dropdown.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams.png" /> |
| :-------------------------------------------------------------------------------------------: |

This will give you a table view of the team's tabular data.

In LIGA Esports Manager, there are 5 divisions that teams are grouped into. The higher a team's prestige, the better. So if you would like to modify just the team names in the Premier division, you would only modify the teams with a prestige level of `4`.

| Division     | Prestige |
| ------------ | -------- |
| Open         | 0        |
| Intermediate | 1        |
| Main         | 2        |
| Advanced     | 3        |
| Premier      | 4        |

Clicking on the "prestige" column sorts the teams from highest to lowest prestige. You can also filter teams by a specific prestige value by entering the desired number in the textbox beneath the column header.

For example, to display only the teams in the Premier division, type in `=4` in the filter textbox under the prestige column header.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams-filter.png" /> |
| :--------------------------------------------------------------------------------------------------: |

# Player Names

TBD

# Team Logos

TBD

# Federations

In LIGA Esports Manager every team is part of one of two federations.

When making changes to the database, such as when changing the country of a team, it is important to keep the balance of the Federations and only re-assign a country within the same Federation.

## Electronic Sports Europa

| id  | Name                             |
| --- | -------------------------------- |
| 1   | Andorra                          |
| 2   | United Arab Emirates             |
| 3   | Afghanistan                      |
| 6   | Albania                          |
| 7   | Armenia                          |
| 8   | Angola                           |
| 11  | American Samoa                   |
| 12  | Austria                          |
| 13  | Australia                        |
| 15  | Åland                            |
| 16  | Azerbaijan                       |
| 17  | Bosnia and Herzegovina           |
| 19  | Bangladesh                       |
| 20  | Belgium                          |
| 21  | Burkina Faso                     |
| 22  | Bulgaria                         |
| 23  | Bahrain                          |
| 24  | Burundi                          |
| 25  | Benin                            |
| 28  | Brunei                           |
| 33  | Bhutan                           |
| 35  | Botswana                         |
| 36  | Belarus                          |
| 39  | Cocos [Keeling] Islands          |
| 40  | Democratic Republic of the Congo |
| 41  | Central African Republic         |
| 42  | Republic of the Congo            |
| 43  | Switzerland                      |
| 44  | Ivory Coast                      |
| 45  | Cook Islands                     |
| 47  | Cameroon                         |
| 48  | China                            |
| 52  | Cape Verde                       |
| 54  | Christmas Island                 |
| 55  | Cyprus                           |
| 56  | Czech Republic                   |
| 57  | Germany                          |
| 58  | Djibouti                         |
| 59  | Denmark                          |
| 62  | Algeria                          |
| 64  | Estonia                          |
| 65  | Egypt                            |
| 66  | Western Sahara                   |
| 67  | Eritrea                          |
| 68  | Spain                            |
| 69  | Ethiopia                         |
| 70  | Finland                          |
| 71  | Fiji                             |
| 73  | Micronesia                       |
| 74  | Faroe Islands                    |
| 75  | France                           |
| 76  | Gabon                            |
| 77  | United Kingdom                   |
| 79  | Georgia                          |
| 81  | Guernsey                         |
| 82  | Ghana                            |
| 83  | Gibraltar                        |
| 85  | Gambia                           |
| 86  | Guinea                           |
| 88  | Equatorial Guinea                |
| 89  | Greece                           |
| 92  | Guam                             |
| 93  | Guinea-Bissau                    |
| 95  | Hong Kong                        |
| 98  | Croatia                          |
| 100 | Hungary                          |
| 101 | Indonesia                        |
| 102 | Ireland                          |
| 103 | Israel                           |
| 104 | Isle of Man                      |
| 105 | India                            |
| 106 | British Indian Ocean Territory   |
| 107 | Iraq                             |
| 108 | Iran                             |
| 109 | Iceland                          |
| 110 | Italy                            |
| 111 | Jersey                           |
| 113 | Jordan                           |
| 114 | Japan                            |
| 115 | Kenya                            |
| 116 | Kyrgyzstan                       |
| 117 | Cambodia                         |
| 118 | Kiribati                         |
| 119 | Comoros                          |
| 121 | North Korea                      |
| 122 | South Korea                      |
| 123 | Kuwait                           |
| 125 | Kazakhstan                       |
| 126 | Laos                             |
| 127 | Lebanon                          |
| 129 | Liechtenstein                    |
| 130 | Sri Lanka                        |
| 131 | Liberia                          |
| 132 | Lesotho                          |
| 133 | Lithuania                        |
| 134 | Luxembourg                       |
| 135 | Latvia                           |
| 136 | Libya                            |
| 137 | Morocco                          |
| 138 | Monaco                           |
| 139 | Moldova                          |
| 140 | Montenegro                       |
| 142 | Madagascar                       |
| 143 | Marshall Islands                 |
| 144 | North Macedonia                  |
| 145 | Mali                             |
| 146 | Myanmar [Burma]                  |
| 147 | Mongolia                         |
| 148 | Macao                            |
| 149 | Northern Mariana Islands         |
| 151 | Mauritania                       |
| 153 | Malta                            |
| 154 | Mauritius                        |
| 155 | Maldives                         |
| 156 | Malawi                           |
| 158 | Malaysia                         |
| 159 | Mozambique                       |
| 160 | Namibia                          |
| 161 | New Caledonia                    |
| 162 | Niger                            |
| 163 | Norfolk Island                   |
| 164 | Nigeria                          |
| 166 | Netherlands                      |
| 167 | Norway                           |
| 168 | Nepal                            |
| 169 | Nauru                            |
| 170 | Niue                             |
| 171 | New Zealand                      |
| 172 | Oman                             |
| 175 | French Polynesia                 |
| 176 | Papua New Guinea                 |
| 177 | Philippines                      |
| 178 | Pakistan                         |
| 179 | Poland                           |
| 181 | Pitcairn Islands                 |
| 183 | Palestine                        |
| 184 | Portugal                         |
| 185 | Palau                            |
| 187 | Qatar                            |
| 188 | Réunion                          |
| 189 | Romania                          |
| 190 | Serbia                           |
| 191 | Russia                           |
| 192 | Rwanda                           |
| 193 | Saudi Arabia                     |
| 194 | Solomon Islands                  |
| 195 | Seychelles                       |
| 196 | Sudan                            |
| 197 | Sweden                           |
| 198 | Singapore                        |
| 199 | Saint Helena                     |
| 200 | Slovenia                         |
| 201 | Svalbard and Jan Mayen           |
| 202 | Slovakia                         |
| 203 | Sierra Leone                     |
| 204 | San Marino                       |
| 205 | Senegal                          |
| 206 | Somalia                          |
| 208 | South Sudan                      |
| 209 | São Tomé and Príncipe            |
| 212 | Syria                            |
| 213 | Swaziland                        |
| 215 | Chad                             |
| 217 | Togo                             |
| 218 | Thailand                         |
| 219 | Tajikistan                       |
| 220 | Tokelau                          |
| 221 | East Timor                       |
| 222 | Turkmenistan                     |
| 223 | Tunisia                          |
| 224 | Tonga                            |
| 225 | Turkey                           |
| 227 | Tuvalu                           |
| 228 | Taiwan                           |
| 229 | Tanzania                         |
| 230 | Ukraine                          |
| 231 | Uganda                           |
| 232 | U.S. Minor Outlying Islands      |
| 235 | Uzbekistan                       |
| 236 | Vatican City                     |
| 241 | Vietnam                          |
| 242 | Vanuatu                          |
| 243 | Wallis and Futuna                |
| 244 | Samoa                            |
| 245 | Kosovo                           |
| 246 | Yemen                            |
| 247 | Mayotte                          |
| 248 | South Africa                     |
| 249 | Zambia                           |
| 250 | Zimbabwe                         |

## Electronic Sports Americas

| id  | Name                                         |
| --- | -------------------------------------------- |
| 4   | Antigua and Barbuda                          |
| 5   | Anguilla                                     |
| 9   | Antarctica                                   |
| 10  | Argentina                                    |
| 14  | Aruba                                        |
| 18  | Barbados                                     |
| 26  | Saint Barthélemy                             |
| 27  | Bermuda                                      |
| 29  | Bolivia                                      |
| 30  | Bonaire                                      |
| 31  | Brazil                                       |
| 32  | Bahamas                                      |
| 34  | Bouvet Island                                |
| 37  | Belize                                       |
| 38  | Canada                                       |
| 46  | Chile                                        |
| 49  | Colombia                                     |
| 50  | Costa Rica                                   |
| 51  | Cuba                                         |
| 53  | Curacao                                      |
| 60  | Dominica                                     |
| 61  | Dominican Republic                           |
| 63  | Ecuador                                      |
| 72  | Falkland Islands                             |
| 78  | Grenada                                      |
| 80  | French Guiana                                |
| 84  | Greenland                                    |
| 87  | Guadeloupe                                   |
| 90  | South Georgia and the South Sandwich Islands |
| 91  | Guatemala                                    |
| 94  | Guyana                                       |
| 96  | Heard Island and McDonald Islands            |
| 97  | Honduras                                     |
| 99  | Haiti                                        |
| 112 | Jamaica                                      |
| 120 | Saint Kitts and Nevis                        |
| 124 | Cayman Islands                               |
| 128 | Saint Lucia                                  |
| 141 | Saint Martin                                 |
| 150 | Martinique                                   |
| 152 | Montserrat                                   |
| 157 | Mexico                                       |
| 165 | Nicaragua                                    |
| 173 | Panama                                       |
| 174 | Peru                                         |
| 180 | Saint Pierre and Miquelon                    |
| 182 | Puerto Rico                                  |
| 186 | Paraguay                                     |
| 207 | Suriname                                     |
| 210 | El Salvador                                  |
| 211 | Sint Maarten                                 |
| 214 | Turks and Caicos Islands                     |
| 216 | French Southern Territories                  |
| 226 | Trinidad and Tobago                          |
| 233 | United States                                |
| 234 | Uruguay                                      |
| 237 | Saint Vincent and the Grenadines             |
| 238 | Venezuela                                    |
| 239 | British Virgin Islands                       |
| 240 | U.S. Virgin Islands                          |
