With apized your endpoints offer quite a bit more that your standard REST endpoint. You can ask for what you need and
get exactly what you ask for, get multiple resources with a single request and make use of advanced filtering without having
to write a single line of code beyond your model.

GET `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa`

```json
{
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa",
  "name": "Org A",
  "employees": [
    "e9fa40a7-3044-4328-82e9-f710a0911452",
    "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
  ]
}
```

GET `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa/employee/e9fa40a7-3044-4328-82e9-f710a0911452`

```json
{
  "id": "e9fa40a7-3044-4328-82e9-f710a0911452",
  "name": "Sen Eng",
  "age": 35
}
```

#### Field filtering

No more over or under fetching of data, get exactly and only what you need.

GET `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa?fields=name`

```json
{
  "name": "Org A",
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa"
}
```

### Model drilling

Get related data with one single request. We do model drilling for both queries and mutations.

GET `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa?fields=name,employees.name`

```json
{
  "employees": [
    {
      "name": "Sen Eng",
      "id": "e9fa40a7-3044-4328-82e9-f710a0911452"
    },
    {
      "name": "Jun Eng",
      "id": "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
    }
  ],
  "name": "Org A",
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa"
}
```


### Smaller payloads

Send only what needs to change instead of having to send the whole object.

PUT `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa?fields=name`
```json
{
    "name": "Organization A"
}
```

```json
{
    "name": "Organization A",
    "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa"
}
```

Which also works with model drilling.

PUT `/organizations/3fedcab7-97b7-4f81-b49f-2a70864f7cfa?fields=name,employees.name`
```json
{
    "name": "Organization A",
    "employees": [
        {
            "name": "John Smith",
            "id": "e9fa40a7-3044-4328-82e9-f710a0911452"
        },
        "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
    ]
}
```

```json
{
  "employees": [
    {
      "name": "John Smith",
      "id": "e9fa40a7-3044-4328-82e9-f710a0911452"
    },
    {
      "name": "Jun Eng",
      "id": "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
    }
  ],
  "name": "Organization A",
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa"
}
```

### Searching

Because apized understands your model you get querying out of the box for any field. This also extends to models you
might be fetching via model drilling.

GET `/organizations?search=name=Org%20A`

```json
{
  "employees": [
    "e9fa40a7-3044-4328-82e9-f710a0911452",
    "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
  ],
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa",
  "name": "Org A",
  "version": 0,
  "createdBy": "d568705a-a581-4923-828b-0f97c0891163",
  "createdAt": 1675363907394,
  "lastUpdatedBy": null,
  "lastUpdatedAt": 1675363907394,
  "metadata": {}
}
```

GET `/organizations?search=employee.name~=Sen`

```json
{
  "employees": [
    "e9fa40a7-3044-4328-82e9-f710a0911452",
    "f0203a8f-cb3b-430b-a866-cdf7ea1ed730"
  ],
  "id": "3fedcab7-97b7-4f81-b49f-2a70864f7cfa",
  "name": "Org A",
  "version": 0,
  "createdBy": "d568705a-a581-4923-828b-0f97c0891163",
  "createdAt": 1675363907394,
  "lastUpdatedBy": null,
  "lastUpdatedAt": 1675363907394,
  "metadata": {}
}
```