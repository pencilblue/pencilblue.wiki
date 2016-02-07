### IN DESIGN
***

This documentation refers to the design that will be used to refactor the current navigation structures (sections, etc).  

# Design approaches

## Integrated Design
Integrate both the navigation and navigation map items into the data structure for the navigation item.  This would include calculated fields such as ```ancestorPath: "/aj29isau1ja/19uaj1ah"``` which would provide the path from the current node to the root of the tree.  

This approach comes with various complexities.  Most of all it forces us to move toward stored procedures.  This adds additional complexity to the system as it must ensure that these procedures exist.  Maintenance of these procedures, as platform evolves, also becomes a consideration.  

The upside is that it makes querying for structures extremely easy because we can quickly narrow down all nodes that inherit from one another.  This lookup would be insanely fast because we could index the field.

The downside becomes that we allow users to drag/drop the navigation structure.  This means that we would have to put/post changes to each node.  In the world of REST this becomes a lot of computation that shouldn't be necessary and could allow things to get out of sync due to the parallel calls made from the browser.  

The last nail in the coffin is that design will only support trees.  In reality, the structure could be a graph where a node is used in more than one place.  In this scenario the node cannot have multiple ancestry paths.  In the interest of looking for what we can expand to in the future this design will not work.

## Separation of Navigation Nodes & Map
The navigation items are completely separate from the navigation map.  Navigation items are only responsible for knowing what they provide links to.  The navigation structure remains responsible for creating the structure outline and is stored separately.  Primarily, in cache.  

This design alleviates the need for stored procedures.  It also allows for the UI to allow for the building of the map structure and post it back at one time.  Thus, reducing the amount of network traffic and DB pressure.  The flexibility of the design will allow for multiple navigation maps to be built from the same pool of navigation nodes.  In the future, we might be able to build out the admin and the site navigation from a single UI.  It would also be a great way to provide A/B testing if you wanted to see which nav menu had the lowest bounce rate, for example.

## Open Questions & Challenges
* How do we stay backward compatible?
** The current mindset is to have a button or migration script to transfer the current navigation set over to the new collection
* What happens when a parent in the navigation map gets deleted?
** The new APIs and services will enforce a validation rule that prevents nodes from being deleted that are currently in use.  Only inactive/orphaned nodes will be allowed to be deleted.

## API
GET /api/content/navigation/items
```
{
  data: [
    {
      _id: "9032ieow0qio"
    }
  ],
  total: 10,
  count: 1,
  offset: 0,
  limit: 1
}
```

POST /api/content/navigation/items
```
{
  type: "container,link,page,article"
  openInNewWindow: false,
  link: "empty, URL, object id"
}
```

PUT /api/content/navigation/items/:id
```
{
  _id: "39woi29qiowlk",
  type: "container,link,page,article"
  openInNewWindow: false,
  link: "empty, URL, object id"
}
```

GET /api/content/navigation/items/:id
```
{
  _id: "39woi29qiowlk",
  type: "container,link,page,article"
  openInNewWindow: false,
  link: "empty, URL, object id"
}
```

DELETE /api/content/navigation/items/:id
```
204 NO CONTENT
```

GET /api/content/navigation/map/site
```
data: [
    {
      ...
    }
  ],
  count: 1,
  itemIds: [
    //an array of the IDs used in the nav structure
  ]
}
```

PUT /api/content/navigation/map/site
```
{
  ...
}
```

## Proposed UI Changes
The UI should provide a new "Inactive" or unused nodes section.  It will contain the nodes not being used by the site.  This list is calculated by calling the ```GET /api/content/navigation/items``` API and subtracting out the ones not included in the ```itemIds``` property of the call to ```GET /api/content/navigation/map/site```.

## Service & Controller Prototypes
Two service prototypes will be created:
* NavigationItemService
* NavigationMapService

Two Controller Prototype will be Created:
* NavigationItemApiController
* NavigationMapApiController

