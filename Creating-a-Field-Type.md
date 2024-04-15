# What is a Field Type?

A field type is an abstraction that Fieldz uses to allow multiple concurrent matches to play at once.

## Why do we need this?

See the AYSO field size specifications.

<details>
<summary>Expand</summary>
<table class="wikitable">
<tbody><tr>
<th colspan="6">Field Sizes by Age Division
</th></tr>
<tr>
<td>
</td>
<td>Schoolyard
<p>6U, 7U, 8U
</p>
</td>
<td>9U, 10U
</td>
<td>11U, 12U
</td>
<td>13U, 14U
</td>
<td>15U, 16U
<p>17U, 18U
</p>
</td></tr>
<tr>
<td>Length (Yards)
</td>
<td>25 to 35
</td>
<td>55 to 65
</td>
<td>70 to 80
</td>
<td>100 to 130
</td>
<td>100 to 130
</td></tr>
<tr>
<td>Width (Yards)
</td>
<td>15 to 25
</td>
<td>35 to 45
</td>
<td>45 to 55
</td>
<td>50 to 100
</td>
<td>50 to 100
</td></tr>
<tr>
<td>Center Circle Radius
<p>(Yards)
</p>
</td>
<td>5
</td>
<td>8
</td>
<td>8
</td>
<td colspan="2">10
</td></tr>
<tr>
<td>Goal Area
<p>Length/Width (Yards)
</p>
</td>
<td>None
</td>
<td>4 x 8
</td>
<td>5 x 16
</td>
<td colspan="2">6 x 20
</td></tr>
<tr>
<td>Penalty Area
<p>Length/Width (Yards)
</p>
</td>
<td>None
</td>
<td>12 x 24
</td>
<td>14 x 36
</td>
<td colspan="2">18 x 44
</td></tr>
<tr>
<td>Goal Line to Penalty
<p>Spot (Yards)
</p>
</td>
<td>None
</td>
<td>10
</td>
<td>10
</td>
<td colspan="2">12
</td></tr>
<tr>
<td>Max Goal Size
<p>Height/Width (Feet)
</p>
</td>
<td>4 x 6
</td>
<td>6.5 x 18.5
</td>
<td>7 x 21
</td>
<td colspan="2">8 x 24
</td></tr>
<tr>
<td>Recommended
<p>Goal Size (Feet)
</p>
</td>
<td>4 x 6
</td>
<td>6.5 x 12
</td>
<td>6.5 x 18.5
</td>
<td colspan="2">8 x 24
</td></tr></tbody></table>
</details>

As you can see, sometimes different age groups play on the same size of field. This means that we need to specify for what age group does each time slot of field space support. This feature also allows region administrators to place their time slots such that games in the middle of the day are for younger children while early-morning/dusk time slots are for older age groups.

# Step-by-step guide to create a field type

This step is required to create a reservation. 

## In the app's main menu, visit the `Field Types` Tab.
<details>
<summary>Where do I click?</summary>
<pre>
<img src="https://github.com/mrodz/fieldz-desktop/assets/79176075/5b157f10-e6db-44b5-bb81-160cbf0795e6" />
<br/>
<img src="https://github.com/mrodz/fieldz-desktop/assets/79176075/700d6e79-f6bd-4e1b-bb07-681306acb290" />
</pre>
</details>

## Click the button that says `+ New Type`
![image](https://github.com/mrodz/fieldz-desktop/assets/79176075/f4737ae8-113d-4d47-8cb2-ab0d91aced62)

### What does each property mean?
#### Title
This is a title that can be used to generalize the teams that can use a field.
#### Color
You may change the color of this field type by clicking on the colored circle. This will help you distinguish the different types of reservations you've made.
#### Description
This is optional, you can add notes here however you wish.
#### Default matches per field space
You can specify the default amount of many concurrent matches that can be played at once. For example, if you know your fields are all relatively the same size, you can specify that a `u18` field type can have one concurrent match, while a `u6` field type can have four concurrent matches. This default is not locked; you can also create per-field-and-field-type sizing.
