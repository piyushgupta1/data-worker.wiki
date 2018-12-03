### Examples

#### With nesting and order of elements maintained
```javascript
import { AggregatorMode, dw, GroupingMode, Operation, SortingMode } from 'data-worker';

const sampleData = [
  { dep: 'First Top', name: 'First child', model: 'value1', size: '320' },
  { dep: 'First Top', name: 'SECOND CHILD', model: 'value1', size: '320' },
  { dep: 'Second Top', name: 'First Child', model: 'value1', size: '320' },
  { dep: 'Second Top', name: 'SECOND CHILD', model: 'value1', size: '320' },
  { dep: 'Third Top', name: 'First Child', model: 'value2', size: '320' },
  { dep: 'Third Top', name: 'Second Child', model: 'value1', size: '320' },
]
 dw.group({
          mode: GroupingMode.ONLY_GROUP,
          flat: false,
          groupOn: ['dep', 'name']
        })
        .execute(sampleData)

 // Or to add sorting of keys as well

 dw.group({
        mode: GroupingMode.GROUP_SORT,
        flat: false,
        groupingOptions: [
          { sortMode: SortingMode.ASC, attribute: 'dep' },
          { sortMode: SortingMode.ASC, attribute: 'name' }
        ]
      }).execute(sampleData)

//result 
[
  {
    "key": "First Top",
    "values": [
      {
        "key": "First child",
        "values": [
          {
            "dep": "First Top",
            "name": "First child",
            "model": "value1",
            "size": "320"
          }
        ]
      },
      {
        "key": "SECOND child",
        "values": [
          {
            "dep": "First Top",
            "name": "SECOND child",
            "model": "value1",
            "size": "320"
          }
        ]
      }
    ]
  },
  {
    "key": "Second Top",
    "values": [
      {
        "key": "First child",
        "values": [
          {
            "dep": "Second Top",
            "name": "First child",
            "model": "value1",
            "size": "320"
          }
        ]
      },
      {
        "key": "SECOND child",
        "values": [
          {
            "dep": "Second Top",
            "name": "SECOND child",
            "model": "value1",
            "size": "320"
          }
        ]
      }
    ]
  },
  {
    "key": "Third Top",
    "values": [
      {
        "key": "First child",
        "values": [
          {
            "dep": "Third Top",
            "name": "First child",
            "model": "value1",
            "size": "320"
          }
        ]
      },
      {
        "key": "Second child",
        "values": [
          {
            "dep": "Third Top",
            "name": "Second child",
            "model": "value1",
            "size": "320"
          }
        ]
      }
    ]
  }
]
```

#### With flat and order of elements not manitained
```javascript
import { AggregatorMode, dw, GroupingMode, Operation, SortingMode } from 'data-worker';

const sampleData = [
  { dep: 'First Top', name: 'First child', model: 'value1', size: '320' },
  { dep: 'First Top', name: 'SECOND CHILD', model: 'value1', size: '320' },
  { dep: 'Second Top', name: 'First Child', model: 'value1', size: '320' },
  { dep: 'Second Top', name: 'SECOND CHILD', model: 'value1', size: '320' },
  { dep: 'Third Top', name: 'First Child', model: 'value2', size: '320' },
  { dep: 'Third Top', name: 'Second Child', model: 'value1', size: '320' },
]

 dw.group({
          mode: GroupingMode.ONLY_GROUP,
          flat: true,
          groupOn: ['dep', 'name']
        }).execute(sampleData)

//result 
[
  {
    "dep": "First Top",
    "name": "First Child",
    "values": [
      {
        "dep": "First Top",
        "name": "First child",
        "model": "value1",
        "size": "320"
      }
    ]
  },
  {
    "dep": "First Top",
    "name": "SECOND Child",
    "values": [
      {
        "dep": "First Top",
        "name": "SECOND child",
        "model": "value1",
        "size": "320"
      }
    ]
  },
  {
    "dep": "Second Top",
    "name": "First Child",
    "values": [
      {
        "dep": "Second Top",
        "name": "First child",
        "model": "value1",
        "size": "320"
      }
    ]
  },
  {
    "dep": "Second Top",
    "name": "SECOND Child",
    "values": [
      {
        "dep": "Second Top",
        "name": "SECOND child",
        "model": "value1",
        "size": "320"
      }
    ]
  },
  {
    "dep": "Third Top",
    "name": "First Child",
    "values": [
      {
        "dep": "Third Top",
        "name": "First child",
        "model": "value1",
        "size": "320"
      }
    ]
  },
  {
    "dep": "Third Top",
    "name": "Second Child",
    "values": [
      {
        "dep": "Third Top",
        "name": "Second child",
        "model": "value1",
        "size": "320"
      }
    ]
  }
]
```