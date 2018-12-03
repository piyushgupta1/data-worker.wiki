# Aggregation

## Operations Available
-  SUM
-  MEAN
-  AVERAGE
-  NANMEAN
-  MINIMUN
-  MAXIMUM
-  MEDIAN
-  VARIANCE
-  Q3
-  Q1
-  STDEV

# Aggregation Examples

## Grouping (Flat) with Aggregation

``` javascript
import { AggregatorMode, dw, GroupingMode, Operation, SortingMode } from 'data-worker';
const result = dw
      .group({
        mode: GroupingMode.GROUP_SORT,
        flat: true,
        groupingOptions: [
          { sortMode: SortingMode.ASC, attribute: 'dep' },
          { sortMode: SortingMode.ASC, attribute: 'name' }
        ]
      })
      .aggregate({
        aggr: [Operation.AVERAGE],
        attrs: ['size1'],
        mode: AggregatorMode.ARRAY_MODE
      })
      .execute(sampleData)
// results
[
  {
    "dep": "First Top",
    "name": "First child",
    "AVERAGE_size1": 100
  },
  {
    "dep": "First Top",
    "name": "SECOND CHILD",
    "AVERAGE_size1": 100
  },
  {
    "dep": "Second Top",
    "name": "First Child",
    "AVERAGE_size1": 100
  },
  {
    "dep": "Second Top",
    "name": "SECOND CHILD",
    "AVERAGE_size1": 100
  },
  {
    "dep": "Third Top",
    "name": "First Child",
    "AVERAGE_size1": 100
  },
  {
    "dep": "Third Top",
    "name": "Second Child",
    "AVERAGE_size1": 100
  }
]
```
## Grouping (Nested) with Aggregation

``` javascript
import { AggregatorMode, dw, GroupingMode, Operation, SortingMode } from 'data-worker';
const result = dw
      .group({
        mode: GroupingMode.GROUP_SORT,
        flat: false,
        groupingOptions: [
          { sortMode: SortingMode.ASC, attribute: 'dep' },
          { sortMode: SortingMode.ASC, attribute: 'name' }
        ]
      })
      .aggregate({
        aggr: [Operation.AVERAGE],
        attrs: ['size1'],
        mode: AggregatorMode.ARRAY_MODE
      })
      .execute(sampleData)

// Result
[
  {
    "key": "First Top",
    "values": [
      {
        "key": "First child",
        "AVERAGE_size1": 100
      },
      {
        "key": "SECOND CHILD",
        "AVERAGE_size1": 100
      }
    ]
  },
  {
    "key": "Second Top",
    "values": [
      {
        "key": "First Child",
        "AVERAGE_size1": 100
      },
      {
        "key": "SECOND CHILD",
        "AVERAGE_size1": 100
      }
    ]
  },
  {
    "key": "Third Top",
    "values": [
      {
        "key": "First Child",
        "AVERAGE_size1": 100
      },
      {
        "key": "Second Child",
        "AVERAGE_size1": 100
      }
    ]
  }
]
```
## Aggregation No Group

```
import { AggregatorMode, dw, GroupingMode, Operation, SortingMode } from 'data-worker';
const result = dw
      .aggregate({
        aggr: [Operation.AVERAGE],
        attrs: ['size1'],
        mode: AggregatorMode.ARRAY_MODE
      })
      .execute(sampleData)

// Result
{"AVERAGE_size1":100}
```


### Sample Data

``` javascript
const sampleData=[{
        "size2": "100",
        "size1": "NaN",
        "dep": "First Top",
        "name": "First child",
        "model": "value1",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "NaN",
        "dep": "First Top",
        "name": "First child",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "First child",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "First child",
        "model": "value4",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "SECOND CHILD",
        "model": "value1",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "SECOND CHILD",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "SECOND CHILD",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "First Top",
        "name": "SECOND CHILD",
        "model": "value4",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "First Child",
        "model": "value1",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "First Child",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "First Child",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "First Child",
        "model": "value4",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "SECOND CHILD",
        "model": "value1",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "SECOND CHILD",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "SECOND CHILD",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Second Top",
        "name": "SECOND CHILD",
        "model": "value4",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "First Child",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "First Child",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "First Child",
        "model": "value4",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "First Child",
        "model": "value5",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "Second Child",
        "model": "value1",
        "size": "320"
    },
    {
        "size2": "100",
        "size1": "100",
        "dep": "Third Top",
        "name": "Second Child",
        "model": "value2",
        "size": "320"
    },
    {
        "size2": "10d",
        "size1": "100",
        "dep": "Third Top",
        "name": "Second Child",
        "model": "value3",
        "size": "320"
    },
    {
        "size2": "10q",
        "size1": "100",
        "dep": "Third Top",
        "name": "Second Child",
        "model": "value4",
        "size": "320"
    }
]
```
