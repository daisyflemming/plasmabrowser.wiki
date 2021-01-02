# Task Description
Create a service to parse and display RNA-sequencing (RNA-seq) data. We’ve provided a JSON file with example data that represents gene expression (count) as a function of genomic position (range). The structure of the object is as follows:

`{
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
`
Please build a system that includes the following:
1. A back-end script to ingest the JSON object from a local file and/or read it directly from
the remote URL.
2. An API endpoint that returns the JSON payload.
3. A web interface to request and display results returned by your API, including a visual
representation of gene expression over genomic position.
4. Bonus: ​The JSON object also contains an “annotations” field; the ​start​and ​end​fields represent the beginning and end of each annotation. Include these annotated regions in your visualization.

## Challenge Details
We would like to see your creativity, design sense, and technical skills when solving this challenge. You may use any programming language, library, or service so long as it is publicly available. Please keep in mind that we are evaluating your software experience, so consider your design, build, and testing system and have clear documentation around how the codebase works.

Your submission should include clear instructions for installing and running your application.
We prefer that your solution focuses primarily on robust front-end architecture and paradigms, including modern tooling, UI/UX, and visual design. How might you create an aesthetically pleasing, intuitive interface that helps scientists realize deep understandings of genomic data?

