# tethysdash-plugin-hydroserver

A Tethys Dash plugin that provides a collection of HydroServer visualizations

> [!NOTE]
> This plugin uses the secret argument feature that was added to Tethys Dash in version `0.20.5`.
> Because of this, Tethys Dash version `0.20.5` or later is required to use this plugin.

## Connecting to HydroServer

Every visualization in this plugin connects to HydroServer through a single `connection` argument. It
is a secret argument, so Tethys Dash stores it encrypted and never sends its value back to the browser.

Enter the connection as the host URL and API key joined by a `|`:

```
https://www.hydroserver.org|your-api-key
```

Combining the host and key into one secret keeps the key safe from those who have edit access. If the
host URL and key were separate arguments, anyone with edit access could change the host URL to their own
server, allowing them to gain access to the API key by sending it to their own server.

## HydroServer Datastream Plot

The **HydroServer Datastream Plot** visualization plots a single datastream's observations over time
as a Plotly line chart. You configure it with the HydroServer connection (see
[Connecting to HydroServer](#connecting-to-hydroserver)), the datastream's id, plus an optional start
and end date to limit the time range.

The y-axis is labeled with the datastream's observed property and unit (for example,
`Temperature (degC)`), and the x-axis is the observation date. If the observed property or unit can't
be read, the axis falls back to `Unknown`, and if the datastream has no observations in the selected
range the chart renders empty with a "No Data" label rather than failing.

Dates are clamped to the datastream's available period: a start or end date earlier or later than the
datastream's own range is pulled back to that range, and if a date is omitted the datastream's full
period is used. This means you can pick any date when configuring the dashboard without having to know
the datastream's exact extent up front.

## HydroServer Sites Map

The **HydroServer Sites Map** visualization plots the monitoring sites in a workspace as points on a
map. Each site's popup shows its name, code, type, and (when available) description, elevation, and
location. Clicking a site publishes its id to the `HydroServer Site` dashboard variable, so other
components on the dashboard can react to the selection.

### Site type symbology

Each site is symbolized by its `site_type` so the different kinds of sites are distinguishable at a
glance, and this happens automatically:

- Common HydroServer/ODM2 site types are shown with a predefined shape and color.
- Any other site type is automatically given its own distinct shape and color.
- Sites with no site type are shown as a neutral gray circle.

The legend lists only the site types actually present in the workspace, so it always matches what is
on the map. No setup is required — unusual or previously unseen site types are distinguished on their
own.

The predefined symbols for common site types are:

| Site type                    | Shape    | Color     |
| ---------------------------- | -------- | --------- |
| Stream                       | triangle | `#4e79a7` |
| Lake, Reservoir, Impoundment | square   | `#59a14f` |
| Spring                       | star     | `#b07aa1` |
| Well                         | diamond  | `#9c755f` |
| Atmosphere                   | cross    | `#f28e2b` |
| Wetland                      | x        | `#76b7b2` |

## HydroServer Sites Map Layer

The **HydroServer Sites Map Layer** adds a workspace's monitoring sites to an existing map
as a single layer, rather than rendering its own map. You add it to a map in the layer
editor, where it pre-fills the layer's style, legend, and popup settings; from there the
Style, Labels, Legend, and Attributes tabs are yours to adjust.

Unlike the standalone Sites Map, this layer is dynamic: it re-fetches the workspace's sites
each time the map renders, so added, moved, or removed sites stay current without
reconfiguring the dashboard. The popup fields, the `HydroServer Site` click variable,
and the site-type symbology all behave the same as the Sites Map visualization.

The site-type symbology is a snapshot taken when the layer is configured, reflecting the
site types present at that time. If a brand-new site type appears afterward, its sites still
show on the map but use the default gray symbol and are absent from the legend until the
layer is reconfigured.

## HydroServer Datastream Dropdown

The **HydroServer Datastream Dropdown** is a variable input that lets a dashboard viewer pick a
datastream from a workspace. You configure it with the HydroServer connection (see
[Connecting to HydroServer](#connecting-to-hydroserver)), the workspace id, and
an optional site id. It fetches the workspace's datastreams and lists them
in a dropdown, each labeled by its site as `Site Name - Datastream Name` and sorted alphabetically.
If a site id is provided, the dropdown includes only the datastreams that belong to the specified
site as selectable options.

The selected datastream's id is published to the `HydroServer Datastream` dashboard variable, which
other components reference with `${HydroServer Datastream}`. The intended pairing is the HydroServer
Datastream Plot: set the plot's datastream id argument to `${HydroServer Datastream}` and the chart
updates whenever a different datastream is picked.

Because a plugin input re-runs whenever its arguments change, the workspace can itself come from
another variable input — set the dropdown's workspace id to a `${...}` reference and the datastream
list repopulates when the upstream workspace selection changes.

## HydroServer Sites Dropdown

The **HydroServer Sites Dropdown** is a variable input that lets a dashboard viewer pick a site from a
workspace. You configure it with the HydroServer connection (see
[Connecting to HydroServer](#connecting-to-hydroserver)) and the workspace id. Once configured, it
fetches the workspace's sites and lists them alphabetically in a dropdown.

The selected site's id is published to the `HydroServer Site` dashboard variable, which other
components reference with `${HydroServer Site}`. This is the same variable the HydroServer Sites Map and
Sites Map Layer publish when a site is clicked, so the dropdown and the maps are interchangeable ways to
select a site. Selecting from either updates everything that references `${HydroServer Site}`.
