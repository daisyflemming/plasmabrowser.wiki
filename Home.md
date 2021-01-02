# Task Description
Create a service to parse and display RNA-sequencing (RNA-seq) data. We’ve provided a JSON file with example data that represents gene expression (count) as a function of genomic position (range). The structure of the object is as follows:

```
{
  "counts": [
    {
      "count": 0,
      "name": "Plasmid",
      "range": [{ "start": 0, "end": 199 }]
    },
    {
      "count": 383,
      "name": "Plasmid",
      "range": [{ "start": 200, "end": 200 }]
    },
    {
      "count": 473,
      "name": "Plasmid",
      "range": [{ "start": 201, "end": 201 }]
    },
    {
      "count": 497,
      "name": "Plasmid",
      "range": [{ "start": 202, "end": 202 }]
    },
    ... 
  ],
​  "annotations"​: [
    { ​"name"​: ​"Element"​, ​"start"​: ​1272​, ​"end"​: ​1429​ }, 
    ...
  ]   
}
```

Please build a system that includes the following:
1. A back-end script to ingest the JSON object from a local file and/or read it directly from
the remote URL.
2. An API endpoint that returns the JSON payload.
3. A web interface to request and display results returned by your API, including a visual
representation of gene expression over genomic position.
4. Bonus: ​The JSON object also contains an “annotations” field; the ​start​and ​end​fields represent the beginning and end of each annotation. Include these annotated regions in your visualization.

## Notes
* I split the application into 2 pieces: the backend server and the ui front end visualization. This makes logical sense. They can be deployed separately and tested separately. If you have backend vs frontend developers, this also avoids treading on each other.
* The backup handles api calling. Any access to databases or storage buckets in the future, I would also put them there.
* For the front end visualization, I decided to use crosshair instead of zoom and tool tip. My reason being thatimage.png
* if the message that we are trying to deliver is that MmGlul expression is low then it is already quite clear in the image. Unless there is other important information that we can discover by zooming in. Given that there are over 5000 data points, mouse over to a particular point is difficult for users, I opted for crosshair instead. I added a circle on each data point to draw attention - you can see that on steep slopes, naturally there are less points.
* As you can see in the video (link below), it takes a lot longer to plot 5000 data points, another way to speed it up is sampling. For an area where points are just sitting on top of each other, would it make sense to just plot the tips or dips? Usually, at this point, I will be talking to the data scientists for advice.
* Given that the gene sequence may overlap, I added the annotation on separate tracks.
* With this as a prototype, it is also time to go back to the stakeholders for advice so you can refine them.