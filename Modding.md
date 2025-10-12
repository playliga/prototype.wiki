> [!IMPORTANT]
> Before you begin, ensure you have [SQLite Browser](https://sqlitebrowser.org/) installed on your computer.

It is possible to change team and player names using a visual database editor such as SQLite Browser.

You can choose to modify your _current_ save or the "root save" database, which LIGA Esports Manager uses as the foundation for generating new game saves.

# Modifying the Correct Save

## Current Save

This method will only affect your current save and not future saves.

Your current save is located in:

```bash
%APPDATA%\LIGA Esports Manager\saves\save_1.db
```

The number increases with each additional save.

## Root Save

> [!NOTE]
> This is the recommended method.

This method will not affect your _current_ save but will ensure new and subsequent saves will automatically include your modificatons.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\saves
cp saves\save_0.db custom\saves\save_0.db
```

In the next step you will be modifying the custom save you've just created:

```bash
%APPDATA%\LIGA Esports Manager\custom\saves\save_0.db
```

# Team Names

> [!CAUTION]
> Do not move teams from their original [federation](#federations).
>
> For example, you can move a team from USA to Brazil but not from USA to Sweden, as they are in two different federations.
>
> Please refer to the [federations](#federations) section below for a list of country IDs and their federation.

Launch SQLite Browser and open up the save of your choosing.

Once the database loads, click on the "Browse Data" tab and switch to the "Team" table by using the "Table" dropdown.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams.png" /> |
| :-------------------------------------------------------------------------------------------: |

This will give you a table view of the team's tabular data.

In LIGA Esports Manager, there are 5 divisions that teams are grouped into. The higher a team's tier, the better. So if you would like to modify just the team names in the Premier division, you would only modify the teams with a tier level of `4`.

| Division     | Tier |
| ------------ | ---- |
| Open         | 0    |
| Intermediate | 1    |
| Main         | 2    |
| Advanced     | 3    |
| Premier      | 4    |

Clicking on the "tier" column sorts the teams from highest to lowest tier. You can also filter teams by a specific tier value by entering the desired number in the textbox beneath the column header.

For example, to display only the teams in the Premier division, type in `=4` in the filter textbox under the tier column header.

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams-filter.png" /> |
| :--------------------------------------------------------------------------------------------------: |

To change a team's name, double click on the name field to open up the editor and change their name.

Once you're happy with the changes, click on "Apply" and then "Write Changes".

| <img width="100%" height="auto" alt="modding teams table" src="./assets/modding-teams-save.png" /> |
| :------------------------------------------------------------------------------------------------: |

# Player Names

Launch SQLite Browser and open up the save of your choosing.

Once the database loads, click on the "Browse Data" tab and switch to the "Player" table by using the "Table" dropdown.

| <img width="100%" height="auto" alt="modding players table" src="./assets/modding-players.png" /> |
| :-----------------------------------------------------------------------------------------------: |

This will give you a table view of the player's tabular data.

To change a player's name, double click on the name field to open up the editor and change their name.

Once you're happy with the changes, click on "Apply" and then "Write Changes".

| <img width="100%" height="auto" alt="modding players table" src="./assets/modding-players-save.png" /> |
| :----------------------------------------------------------------------------------------------------: |

# Team Logos

Adding custom team logos works very much the same way as modding the team names.

The first thing to do is to create a "blazonry" folder within the app's "custom" folder.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\blazonry
```

Now place your custom logos within the `custom\blazonry` folder.

Launch SQLite Browser and open up the custom save created in the [previous step](#modifying-the-correct-save).

Once the database loads, click on the "Browse Data" tab and switch to the "Team" table by using the "Table" dropdown.

To change a team's logo, double click on the blazon field to open up the editor and change the path to your custom logo:

```bash
custom://blazonry/compLexity.svg
```

Once you're happy with the changes, click on "Apply" and then "Write Changes".

# Player Avatars

Adding custom player avatars works very much the same way as modding the team logos.

The first thing to do is to create an "avatars" folder within the app's "custom" folder.

Run the following in a PowerShell terminal window.

```powershell
cd $env:APPDATA'\LIGA Esports Manager'
mkdir custom\avatars
```

Now place your custom player avatars within the `custom\avatars` folder.

Launch SQLite Browser and open up the custom save created in the [previous step](#modifying-the-correct-save).

Once the database loads, click on the "Browse Data" tab and switch to the "Player" table by using the "Table" dropdown.

To change a player's logo, double click on the avatar field to open up the editor and change the path to your custom avatar:

```bash
custom://avatars/apEX.png
```

Once you're happy with the changes, click on "Apply" and then "Write Changes".

# Map Pool

Launch SQLite Browser and open up the save of your choosing.

Once the database loads, click on the "Browse Data" tab and switch to the "GameVersion" table by using the "Table" dropdown. This will list the IDs of the game you would like to customize the map pool for.

For example, let's add `de_cache` to CS2. Using the table below, you can see that CS2's game version ID is `2`.

| <img width="100%" height="auto" alt="map pool - game version" src="./assets/modding-maps-game.png" /> |
| :---------------------------------------------------------------------------------------------------: |

Now switch over to the "GameMap" table and grab the ID of the map you would like to add. In this example, you want `de_cache` which is `3`.

| <img width="100%" height="auto" alt="map pool - game map" src="./assets/modding-maps-map.png" /> |
| :----------------------------------------------------------------------------------------------: |

Finally, you're ready to add `de_cache` to CS2. Switch over to the "MapPool" table and click "Insert a new record in the current table".

| <img width="100%" height="auto" alt="map pool - insert" src="./assets/modding-maps-insert.png" /> |
| :-----------------------------------------------------------------------------------------------: |

In the modal that opens up, you only need to insert the `gameMapId` and `gameVersionId` values which are `3` and `2`, respectively.

| <img width="100%" height="auto" alt="map pool - insert 2" src="./assets/modding-maps-insert-2.png" /> |
| :---------------------------------------------------------------------------------------------------: |

Once you're happy with the changes, click on "Apply" and then "Write Changes".

The final step is to place the actual map files in the plugins directory that the application uses to load custom maps into Counter-Strike.

Open up a folder to `%APPDATA%\LIGA Esports Manager\plugins` and place the maps in their appropriate game folder.

# Federations

In LIGA Esports Manager every team is part of one of two federations.

When making changes to the database, such as when changing the country of a team, it is important to keep the balance of the Federations and only re-assign a country within the same Federation.

You can run the following query directly in SQLite Browser to get the list of countries within a federation or use the table below.

```sql
SELECT
    c.id AS countryId,
    c.name AS countryName
FROM
    Country c
JOIN
    Continent co ON c.continentId = co.id
JOIN
    Federation f ON co.federationId = f.id
WHERE
    f.name = 'Electronic Sports Europa';
```

<table>
  <thead>
    <tr>
      <th>Electronic Sports Europa</th>
      <th>Electronic Sports Americas</th>
    </tr>
  </thead>
  <tbody valign="top">
    <tr>
      <td>
        <table role="table">
          <thead>
            <tr>
              <th>id</th>
              <th>Name</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>1</td>
              <td>Andorra</td>
            </tr>
            <tr>
              <td>2</td>
              <td>United Arab Emirates</td>
            </tr>
            <tr>
              <td>3</td>
              <td>Afghanistan</td>
            </tr>
            <tr>
              <td>6</td>
              <td>Albania</td>
            </tr>
            <tr>
              <td>7</td>
              <td>Armenia</td>
            </tr>
            <tr>
              <td>8</td>
              <td>Angola</td>
            </tr>
            <tr>
              <td>11</td>
              <td>American Samoa</td>
            </tr>
            <tr>
              <td>12</td>
              <td>Austria</td>
            </tr>
            <tr>
              <td>13</td>
              <td>Australia</td>
            </tr>
            <tr>
              <td>15</td>
              <td>Åland</td>
            </tr>
            <tr>
              <td>16</td>
              <td>Azerbaijan</td>
            </tr>
            <tr>
              <td>17</td>
              <td>Bosnia and Herzegovina</td>
            </tr>
            <tr>
              <td>19</td>
              <td>Bangladesh</td>
            </tr>
            <tr>
              <td>20</td>
              <td>Belgium</td>
            </tr>
            <tr>
              <td>21</td>
              <td>Burkina Faso</td>
            </tr>
            <tr>
              <td>22</td>
              <td>Bulgaria</td>
            </tr>
            <tr>
              <td>23</td>
              <td>Bahrain</td>
            </tr>
            <tr>
              <td>24</td>
              <td>Burundi</td>
            </tr>
            <tr>
              <td>25</td>
              <td>Benin</td>
            </tr>
            <tr>
              <td>28</td>
              <td>Brunei</td>
            </tr>
            <tr>
              <td>33</td>
              <td>Bhutan</td>
            </tr>
            <tr>
              <td>35</td>
              <td>Botswana</td>
            </tr>
            <tr>
              <td>36</td>
              <td>Belarus</td>
            </tr>
            <tr>
              <td>39</td>
              <td>Cocos [Keeling] Islands</td>
            </tr>
            <tr>
              <td>40</td>
              <td>Democratic Republic of the Congo</td>
            </tr>
            <tr>
              <td>41</td>
              <td>Central African Republic</td>
            </tr>
            <tr>
              <td>42</td>
              <td>Republic of the Congo</td>
            </tr>
            <tr>
              <td>43</td>
              <td>Switzerland</td>
            </tr>
            <tr>
              <td>44</td>
              <td>Ivory Coast</td>
            </tr>
            <tr>
              <td>45</td>
              <td>Cook Islands</td>
            </tr>
            <tr>
              <td>47</td>
              <td>Cameroon</td>
            </tr>
            <tr>
              <td>48</td>
              <td>China</td>
            </tr>
            <tr>
              <td>52</td>
              <td>Cape Verde</td>
            </tr>
            <tr>
              <td>54</td>
              <td>Christmas Island</td>
            </tr>
            <tr>
              <td>55</td>
              <td>Cyprus</td>
            </tr>
            <tr>
              <td>56</td>
              <td>Czech Republic</td>
            </tr>
            <tr>
              <td>57</td>
              <td>Germany</td>
            </tr>
            <tr>
              <td>58</td>
              <td>Djibouti</td>
            </tr>
            <tr>
              <td>59</td>
              <td>Denmark</td>
            </tr>
            <tr>
              <td>62</td>
              <td>Algeria</td>
            </tr>
            <tr>
              <td>64</td>
              <td>Estonia</td>
            </tr>
            <tr>
              <td>65</td>
              <td>Egypt</td>
            </tr>
            <tr>
              <td>66</td>
              <td>Western Sahara</td>
            </tr>
            <tr>
              <td>67</td>
              <td>Eritrea</td>
            </tr>
            <tr>
              <td>68</td>
              <td>Spain</td>
            </tr>
            <tr>
              <td>69</td>
              <td>Ethiopia</td>
            </tr>
            <tr>
              <td>70</td>
              <td>Finland</td>
            </tr>
            <tr>
              <td>71</td>
              <td>Fiji</td>
            </tr>
            <tr>
              <td>73</td>
              <td>Micronesia</td>
            </tr>
            <tr>
              <td>74</td>
              <td>Faroe Islands</td>
            </tr>
            <tr>
              <td>75</td>
              <td>France</td>
            </tr>
            <tr>
              <td>76</td>
              <td>Gabon</td>
            </tr>
            <tr>
              <td>77</td>
              <td>United Kingdom</td>
            </tr>
            <tr>
              <td>79</td>
              <td>Georgia</td>
            </tr>
            <tr>
              <td>81</td>
              <td>Guernsey</td>
            </tr>
            <tr>
              <td>82</td>
              <td>Ghana</td>
            </tr>
            <tr>
              <td>83</td>
              <td>Gibraltar</td>
            </tr>
            <tr>
              <td>85</td>
              <td>Gambia</td>
            </tr>
            <tr>
              <td>86</td>
              <td>Guinea</td>
            </tr>
            <tr>
              <td>88</td>
              <td>Equatorial Guinea</td>
            </tr>
            <tr>
              <td>89</td>
              <td>Greece</td>
            </tr>
            <tr>
              <td>92</td>
              <td>Guam</td>
            </tr>
            <tr>
              <td>93</td>
              <td>Guinea-Bissau</td>
            </tr>
            <tr>
              <td>95</td>
              <td>Hong Kong</td>
            </tr>
            <tr>
              <td>98</td>
              <td>Croatia</td>
            </tr>
            <tr>
              <td>100</td>
              <td>Hungary</td>
            </tr>
            <tr>
              <td>101</td>
              <td>Indonesia</td>
            </tr>
            <tr>
              <td>102</td>
              <td>Ireland</td>
            </tr>
            <tr>
              <td>103</td>
              <td>Israel</td>
            </tr>
            <tr>
              <td>104</td>
              <td>Isle of Man</td>
            </tr>
            <tr>
              <td>105</td>
              <td>India</td>
            </tr>
            <tr>
              <td>106</td>
              <td>British Indian Ocean Territory</td>
            </tr>
            <tr>
              <td>107</td>
              <td>Iraq</td>
            </tr>
            <tr>
              <td>108</td>
              <td>Iran</td>
            </tr>
            <tr>
              <td>109</td>
              <td>Iceland</td>
            </tr>
            <tr>
              <td>110</td>
              <td>Italy</td>
            </tr>
            <tr>
              <td>111</td>
              <td>Jersey</td>
            </tr>
            <tr>
              <td>113</td>
              <td>Jordan</td>
            </tr>
            <tr>
              <td>114</td>
              <td>Japan</td>
            </tr>
            <tr>
              <td>115</td>
              <td>Kenya</td>
            </tr>
            <tr>
              <td>116</td>
              <td>Kyrgyzstan</td>
            </tr>
            <tr>
              <td>117</td>
              <td>Cambodia</td>
            </tr>
            <tr>
              <td>118</td>
              <td>Kiribati</td>
            </tr>
            <tr>
              <td>119</td>
              <td>Comoros</td>
            </tr>
            <tr>
              <td>121</td>
              <td>North Korea</td>
            </tr>
            <tr>
              <td>122</td>
              <td>South Korea</td>
            </tr>
            <tr>
              <td>123</td>
              <td>Kuwait</td>
            </tr>
            <tr>
              <td>125</td>
              <td>Kazakhstan</td>
            </tr>
            <tr>
              <td>126</td>
              <td>Laos</td>
            </tr>
            <tr>
              <td>127</td>
              <td>Lebanon</td>
            </tr>
            <tr>
              <td>129</td>
              <td>Liechtenstein</td>
            </tr>
            <tr>
              <td>130</td>
              <td>Sri Lanka</td>
            </tr>
            <tr>
              <td>131</td>
              <td>Liberia</td>
            </tr>
            <tr>
              <td>132</td>
              <td>Lesotho</td>
            </tr>
            <tr>
              <td>133</td>
              <td>Lithuania</td>
            </tr>
            <tr>
              <td>134</td>
              <td>Luxembourg</td>
            </tr>
            <tr>
              <td>135</td>
              <td>Latvia</td>
            </tr>
            <tr>
              <td>136</td>
              <td>Libya</td>
            </tr>
            <tr>
              <td>137</td>
              <td>Morocco</td>
            </tr>
            <tr>
              <td>138</td>
              <td>Monaco</td>
            </tr>
            <tr>
              <td>139</td>
              <td>Moldova</td>
            </tr>
            <tr>
              <td>140</td>
              <td>Montenegro</td>
            </tr>
            <tr>
              <td>142</td>
              <td>Madagascar</td>
            </tr>
            <tr>
              <td>143</td>
              <td>Marshall Islands</td>
            </tr>
            <tr>
              <td>144</td>
              <td>North Macedonia</td>
            </tr>
            <tr>
              <td>145</td>
              <td>Mali</td>
            </tr>
            <tr>
              <td>146</td>
              <td>Myanmar [Burma]</td>
            </tr>
            <tr>
              <td>147</td>
              <td>Mongolia</td>
            </tr>
            <tr>
              <td>148</td>
              <td>Macao</td>
            </tr>
            <tr>
              <td>149</td>
              <td>Northern Mariana Islands</td>
            </tr>
            <tr>
              <td>151</td>
              <td>Mauritania</td>
            </tr>
            <tr>
              <td>153</td>
              <td>Malta</td>
            </tr>
            <tr>
              <td>154</td>
              <td>Mauritius</td>
            </tr>
            <tr>
              <td>155</td>
              <td>Maldives</td>
            </tr>
            <tr>
              <td>156</td>
              <td>Malawi</td>
            </tr>
            <tr>
              <td>158</td>
              <td>Malaysia</td>
            </tr>
            <tr>
              <td>159</td>
              <td>Mozambique</td>
            </tr>
            <tr>
              <td>160</td>
              <td>Namibia</td>
            </tr>
            <tr>
              <td>161</td>
              <td>New Caledonia</td>
            </tr>
            <tr>
              <td>162</td>
              <td>Niger</td>
            </tr>
            <tr>
              <td>163</td>
              <td>Norfolk Island</td>
            </tr>
            <tr>
              <td>164</td>
              <td>Nigeria</td>
            </tr>
            <tr>
              <td>166</td>
              <td>Netherlands</td>
            </tr>
            <tr>
              <td>167</td>
              <td>Norway</td>
            </tr>
            <tr>
              <td>168</td>
              <td>Nepal</td>
            </tr>
            <tr>
              <td>169</td>
              <td>Nauru</td>
            </tr>
            <tr>
              <td>170</td>
              <td>Niue</td>
            </tr>
            <tr>
              <td>171</td>
              <td>New Zealand</td>
            </tr>
            <tr>
              <td>172</td>
              <td>Oman</td>
            </tr>
            <tr>
              <td>175</td>
              <td>French Polynesia</td>
            </tr>
            <tr>
              <td>176</td>
              <td>Papua New Guinea</td>
            </tr>
            <tr>
              <td>177</td>
              <td>Philippines</td>
            </tr>
            <tr>
              <td>178</td>
              <td>Pakistan</td>
            </tr>
            <tr>
              <td>179</td>
              <td>Poland</td>
            </tr>
            <tr>
              <td>181</td>
              <td>Pitcairn Islands</td>
            </tr>
            <tr>
              <td>183</td>
              <td>Palestine</td>
            </tr>
            <tr>
              <td>184</td>
              <td>Portugal</td>
            </tr>
            <tr>
              <td>185</td>
              <td>Palau</td>
            </tr>
            <tr>
              <td>187</td>
              <td>Qatar</td>
            </tr>
            <tr>
              <td>188</td>
              <td>Réunion</td>
            </tr>
            <tr>
              <td>189</td>
              <td>Romania</td>
            </tr>
            <tr>
              <td>190</td>
              <td>Serbia</td>
            </tr>
            <tr>
              <td>191</td>
              <td>Russia</td>
            </tr>
            <tr>
              <td>192</td>
              <td>Rwanda</td>
            </tr>
            <tr>
              <td>193</td>
              <td>Saudi Arabia</td>
            </tr>
            <tr>
              <td>194</td>
              <td>Solomon Islands</td>
            </tr>
            <tr>
              <td>195</td>
              <td>Seychelles</td>
            </tr>
            <tr>
              <td>196</td>
              <td>Sudan</td>
            </tr>
            <tr>
              <td>197</td>
              <td>Sweden</td>
            </tr>
            <tr>
              <td>198</td>
              <td>Singapore</td>
            </tr>
            <tr>
              <td>199</td>
              <td>Saint Helena</td>
            </tr>
            <tr>
              <td>200</td>
              <td>Slovenia</td>
            </tr>
            <tr>
              <td>201</td>
              <td>Svalbard and Jan Mayen</td>
            </tr>
            <tr>
              <td>202</td>
              <td>Slovakia</td>
            </tr>
            <tr>
              <td>203</td>
              <td>Sierra Leone</td>
            </tr>
            <tr>
              <td>204</td>
              <td>San Marino</td>
            </tr>
            <tr>
              <td>205</td>
              <td>Senegal</td>
            </tr>
            <tr>
              <td>206</td>
              <td>Somalia</td>
            </tr>
            <tr>
              <td>208</td>
              <td>South Sudan</td>
            </tr>
            <tr>
              <td>209</td>
              <td>São Tomé and Príncipe</td>
            </tr>
            <tr>
              <td>212</td>
              <td>Syria</td>
            </tr>
            <tr>
              <td>213</td>
              <td>Swaziland</td>
            </tr>
            <tr>
              <td>215</td>
              <td>Chad</td>
            </tr>
            <tr>
              <td>217</td>
              <td>Togo</td>
            </tr>
            <tr>
              <td>218</td>
              <td>Thailand</td>
            </tr>
            <tr>
              <td>219</td>
              <td>Tajikistan</td>
            </tr>
            <tr>
              <td>220</td>
              <td>Tokelau</td>
            </tr>
            <tr>
              <td>221</td>
              <td>East Timor</td>
            </tr>
            <tr>
              <td>222</td>
              <td>Turkmenistan</td>
            </tr>
            <tr>
              <td>223</td>
              <td>Tunisia</td>
            </tr>
            <tr>
              <td>224</td>
              <td>Tonga</td>
            </tr>
            <tr>
              <td>225</td>
              <td>Turkey</td>
            </tr>
            <tr>
              <td>227</td>
              <td>Tuvalu</td>
            </tr>
            <tr>
              <td>228</td>
              <td>Taiwan</td>
            </tr>
            <tr>
              <td>229</td>
              <td>Tanzania</td>
            </tr>
            <tr>
              <td>230</td>
              <td>Ukraine</td>
            </tr>
            <tr>
              <td>231</td>
              <td>Uganda</td>
            </tr>
            <tr>
              <td>232</td>
              <td>U.S. Minor Outlying Islands</td>
            </tr>
            <tr>
              <td>235</td>
              <td>Uzbekistan</td>
            </tr>
            <tr>
              <td>236</td>
              <td>Vatican City</td>
            </tr>
            <tr>
              <td>241</td>
              <td>Vietnam</td>
            </tr>
            <tr>
              <td>242</td>
              <td>Vanuatu</td>
            </tr>
            <tr>
              <td>243</td>
              <td>Wallis and Futuna</td>
            </tr>
            <tr>
              <td>244</td>
              <td>Samoa</td>
            </tr>
            <tr>
              <td>245</td>
              <td>Kosovo</td>
            </tr>
            <tr>
              <td>246</td>
              <td>Yemen</td>
            </tr>
            <tr>
              <td>247</td>
              <td>Mayotte</td>
            </tr>
            <tr>
              <td>248</td>
              <td>South Africa</td>
            </tr>
            <tr>
              <td>249</td>
              <td>Zambia</td>
            </tr>
            <tr>
              <td>250</td>
              <td>Zimbabwe</td>
            </tr>
          </tbody>
        </table>
      </td>
      <td>
        <table role="table">
          <thead>
            <tr>
              <th>id</th>
              <th>Name</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>4</td>
              <td>Antigua and Barbuda</td>
            </tr>
            <tr>
              <td>5</td>
              <td>Anguilla</td>
            </tr>
            <tr>
              <td>9</td>
              <td>Antarctica</td>
            </tr>
            <tr>
              <td>10</td>
              <td>Argentina</td>
            </tr>
            <tr>
              <td>14</td>
              <td>Aruba</td>
            </tr>
            <tr>
              <td>18</td>
              <td>Barbados</td>
            </tr>
            <tr>
              <td>26</td>
              <td>Saint Barthélemy</td>
            </tr>
            <tr>
              <td>27</td>
              <td>Bermuda</td>
            </tr>
            <tr>
              <td>29</td>
              <td>Bolivia</td>
            </tr>
            <tr>
              <td>30</td>
              <td>Bonaire</td>
            </tr>
            <tr>
              <td>31</td>
              <td>Brazil</td>
            </tr>
            <tr>
              <td>32</td>
              <td>Bahamas</td>
            </tr>
            <tr>
              <td>34</td>
              <td>Bouvet Island</td>
            </tr>
            <tr>
              <td>37</td>
              <td>Belize</td>
            </tr>
            <tr>
              <td>38</td>
              <td>Canada</td>
            </tr>
            <tr>
              <td>46</td>
              <td>Chile</td>
            </tr>
            <tr>
              <td>49</td>
              <td>Colombia</td>
            </tr>
            <tr>
              <td>50</td>
              <td>Costa Rica</td>
            </tr>
            <tr>
              <td>51</td>
              <td>Cuba</td>
            </tr>
            <tr>
              <td>53</td>
              <td>Curacao</td>
            </tr>
            <tr>
              <td>60</td>
              <td>Dominica</td>
            </tr>
            <tr>
              <td>61</td>
              <td>Dominican Republic</td>
            </tr>
            <tr>
              <td>63</td>
              <td>Ecuador</td>
            </tr>
            <tr>
              <td>72</td>
              <td>Falkland Islands</td>
            </tr>
            <tr>
              <td>78</td>
              <td>Grenada</td>
            </tr>
            <tr>
              <td>80</td>
              <td>French Guiana</td>
            </tr>
            <tr>
              <td>84</td>
              <td>Greenland</td>
            </tr>
            <tr>
              <td>87</td>
              <td>Guadeloupe</td>
            </tr>
            <tr>
              <td>90</td>
              <td>South Georgia and the South Sandwich Islands</td>
            </tr>
            <tr>
              <td>91</td>
              <td>Guatemala</td>
            </tr>
            <tr>
              <td>94</td>
              <td>Guyana</td>
            </tr>
            <tr>
              <td>96</td>
              <td>Heard Island and McDonald Islands</td>
            </tr>
            <tr>
              <td>97</td>
              <td>Honduras</td>
            </tr>
            <tr>
              <td>99</td>
              <td>Haiti</td>
            </tr>
            <tr>
              <td>112</td>
              <td>Jamaica</td>
            </tr>
            <tr>
              <td>120</td>
              <td>Saint Kitts and Nevis</td>
            </tr>
            <tr>
              <td>124</td>
              <td>Cayman Islands</td>
            </tr>
            <tr>
              <td>128</td>
              <td>Saint Lucia</td>
            </tr>
            <tr>
              <td>141</td>
              <td>Saint Martin</td>
            </tr>
            <tr>
              <td>150</td>
              <td>Martinique</td>
            </tr>
            <tr>
              <td>152</td>
              <td>Montserrat</td>
            </tr>
            <tr>
              <td>157</td>
              <td>Mexico</td>
            </tr>
            <tr>
              <td>165</td>
              <td>Nicaragua</td>
            </tr>
            <tr>
              <td>173</td>
              <td>Panama</td>
            </tr>
            <tr>
              <td>174</td>
              <td>Peru</td>
            </tr>
            <tr>
              <td>180</td>
              <td>Saint Pierre and Miquelon</td>
            </tr>
            <tr>
              <td>182</td>
              <td>Puerto Rico</td>
            </tr>
            <tr>
              <td>186</td>
              <td>Paraguay</td>
            </tr>
            <tr>
              <td>207</td>
              <td>Suriname</td>
            </tr>
            <tr>
              <td>210</td>
              <td>El Salvador</td>
            </tr>
            <tr>
              <td>211</td>
              <td>Sint Maarten</td>
            </tr>
            <tr>
              <td>214</td>
              <td>Turks and Caicos Islands</td>
            </tr>
            <tr>
              <td>216</td>
              <td>French Southern Territories</td>
            </tr>
            <tr>
              <td>226</td>
              <td>Trinidad and Tobago</td>
            </tr>
            <tr>
              <td>233</td>
              <td>United States</td>
            </tr>
            <tr>
              <td>234</td>
              <td>Uruguay</td>
            </tr>
            <tr>
              <td>237</td>
              <td>Saint Vincent and the Grenadines</td>
            </tr>
            <tr>
              <td>238</td>
              <td>Venezuela</td>
            </tr>
            <tr>
              <td>239</td>
              <td>British Virgin Islands</td>
            </tr>
            <tr>
              <td>240</td>
              <td>U.S. Virgin Islands</td>
            </tr>
          </tbody>
        </table>
      </td>
    </tr>
  </tbody>
</table>

# Packaging

| <img width="100%" height="auto" alt="modding cli" src="./assets/modding-tool.png" /> |
| :----------------------------------------------------------------------------------: |

When you're ready to share your mod, it must be packaged as a `.zip` file with a **specific folder structure**. To simplify this process, there is a command-line tool that bootstraps everything for you.

You can [download the tool here](https://github.com/playliga/mods/releases/latest/download/liga-modding-tool.exe).

> [!NOTE]
> Windows may display a security warning because the tool is **not code-signed**.
>
> To install, click on `More Info` and `Run Anyway`.

## File Structure

- The name of the `.zip` file must be the name of your mod.
- The name of the root folder inside the `.zip` file must be called `custom`.
- The metadata JSON file contains mod metadata like title, version, and author.
- The root save file is located in `custom/saves/save_0.db`.

You can view a real example [here](https://github.com/playliga/mods/tree/main/mods/retro-strike).

```txt
mod-name.zip
└── custom/
    └── saves/
        └── save_0.db
    └── metadata.json
```

### Metadata File

The metadata JSON file must be contained within the `custom/metadata.json` folder and is used by the app to identify and display your mod correctly.

- **name**: The display name of your mod.
- **version**: The semantic version string (e.g.: `1.0.0`, `0.3.2-beta.1`).
- **author**: Your name or handle.
- **description**: A short description of what your mod does.

```json
{
  "name": "MOD NAME",
  "version": "0.0.1",
  "author": "YOUR NAME",
  "description": "MOD DESCRIPTION"
}
```

## Publishing

You can publish your mod in two ways:

1. Fork the [modding repository](https://github.com/playliga/mods) and open up a pull request with your mod added to the `mods` folder inside this repo.
2. Upload the `.zip` file to `#mod-releases` in our [discord server](https://discord.gg/ZaEwHfDD5N).
