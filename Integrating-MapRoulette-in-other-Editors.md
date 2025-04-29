*Converted from https://github.com/maproulette/maproulette3/issues/1737*

**The general idea is, to integrate MapRoulette in other editors.**
**This ticket is meant to track the status of discussions within other tickets.**
Please create separate tickets for discussions.

<table>
<thead>
<th>Editor</th>
<th>Tickets</th>
<th>Status</th>
<th>Main UseCase |</th>
</thead>
<tbody>
<tr>
<th>

**GoMap**

</th>
<td>

  * https://github.com/bryceco/GoMap/issues/240
  * MR https://github.com/osmlab/maproulette3/issues/1108

</td>
<td>zzZ; (?)</td>
<td>Solve challenges with local knowledge while walking down the street. Organized efforts by local community (of a city; district) but also discovery of other challenges that happen to be around the corner."

</td>
</tr>
<th>

**StreetComplete** SC

</th>
<td>

* Website: https://streetcomplete.app/
* [Search MR in SC Repo](https://github.com/streetcomplete/StreetComplete/search?q=maproulette&type=issues); _no focussed ticket, yet_ 
* MR _no focussed ticket, yet_</td>

<td>tbd</td>
<td>Same as GoMap

</td>
<tr>
<th>

**MapComplete** MC

</th>
<td>

  * [Search MR in SC Repo](https://github.com/pietervdvn/MapComplete/search?q=maproulette); _no focussed ticket, yet_
  * MR _no focussed ticket, yet_

</td>
<td>tbd</td>
<td>Same as GoMap; Interaction of themes is different. Might be a MC-theme for all MR challenges; might be and integration of specific MR challenges in specific MC-themes; might be a separate ("layer") from the themes…

MC does have a review-and-import-process based on special OSM notes already ([Blogpost](https://www.openstreetmap.org/user/Pieter%20Vander%20Vennet/diary/398782#comment52733)). That process could maybe be updated to use MapRoulette.

</td>
</tr>
<tr>
<th>

**iD**

</th>
<td>

  * [Search MR in iD Repo](https://github.com/openstreetmap/iD/search?q=maproulette&type=issues)
  * MR _no focussed ticket, yet_

</td>
<td>zzZ; (?)</td>
<td>Same workflow and use case as with Notes- and QA-Layers in iD: MR data can be made visible and edited/solved from within iD while editing a specific area.

</td>
</tr>
<tr>
<th>

**RapID**

</th>
<td>

  * Ticket https://github.com/facebook/Rapid/issues/1150
  * PR https://github.com/facebook/Rapid/pull/1221

</td>
<td>Actively being worked on</td>
<td>Right now the focus seems to be on getting the MR data into Rapid. There might be potential to go further to improve the editing experience.</td>
</tr>
<tr>
<th>

**JOSM**

</th>
<td>

  * JOSM Repo: ?
  * MR: ?

</td>
<td>?</td>
<td>Same as iD

</td>
</tr>
<tr>
<th>

**Vespucci**

</th>
<td>

  * Vespucci Repo: https://github.com/MarcusWolschon/osmeditor4android/issues/690
  * MR: Prerequisites for full support are https://github.com/maproulette/maproulette2/issues/476 and https://github.com/osmlab/maproulette3/issues/955

</td>
<td>Implemented but limited</td>
<td>Same as GoMap

</td>
</tr>
<tr>
<th>

**MapRoulette** MR mobile

</th>
<td>

* MR was not discussed, yet (Github Repo search)

</td>
<td>?</td>
<td>Same as StreetComplete and GoMap. But EveryDoor is Cross Plattform (Android + iPhone).</td>
</tr>
<tr>
<th>

**EveryDoor**

</th>
<td>

* Github: https://github.com/Zverik/every_door/
* Website: https://every-door.app/
* MR https://github.com/osmlab/maproulette3/issues/856

</td>
<td>?</td>
<td>Using MR as a separate app to solve local tickets; needs integration with GoMap and Vespucci to solve the given tasks; or only for quick-edit-challenges that do not require an external editor.</td>
</tr>
</tbody>
</table>



---


### Updates to this ticket

* 2022-06-22: MapComplete: [Add comment and link](https://www.openstreetmap.org/user/Pieter%20Vander%20Vennet/diary/398782#comment52733)
* 2023-02-10: Add EveryDoor.
* 2023-12-25: Split iD <> Rapid because there is active work to integrate into Rapid 🥳 
