# ** Work in progress, not released yet. **

# Device queries
In the nodes you can set a json object or msg object to dynamically select devices.

## Basic query
### Get by unique id
To match this rule the device need to be a `sensors` and have his uniqueid set to `00:11:22:33:44:55:66:77-01-1000`.
```json
{
    "device_type": "sensors",
    "uniqueid": "00:11:22:33:44:55:66:77-01-1000"
}
```
The `device_type` can be omitted but in rare cases there can be multiple devices with the same `uniqueid`. See [#77](/deconz-community/node-red-contrib-deconz/issues/77).
```json
{
    "uniqueid": "00:11:22:33:44:55:66:77-01-1000"
}
```
### Get by id
To match this rule the device, need to be a `sensors` and have his id set to 1.
This is not recommended because the id can change.
```json
{
    "device_type": "sensors",
    "device_id": 1
}
```
## Advanced query

The `match` object is a list of key-value rules to match the device data. If it's an empty object none of the device will match.

The `match_method` can be `AND` or `OR`. He needs to match all (`AND`) the condition listed in `match` or at least one (`OR`). By default, the value is `AND`.
See also [Sub Match](#sub-match).

* The key can be a path like `state.on`.
* The value need to be [Strict equality](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Strict_equality) to be able to match.
* If the value is an array the value needs to be equal to at least one of the values.
* Strict equal is used. See also [Complex compare](#complex-compare)

### Base format
```json
{
    "match_method": "AND",
    "match": {
        "state.on": true,
        "state.alert" : "none",
        "type": ["Color temperature light", "Color light"]
    }
}
```

### Complex match
The value can be an object that represent a special condition.

#### Sub Match
Used to do more complex conditions. The key here is not used and can by anything.
* `match_method` the operator, can be `AND` or `OR`. If ommited it's `AND`.
* `match` any valid [match object](#advanced-query). Even an other `match` inside.
To avoid infinite loops the depth is limited to 10 and will not match any devices if he reaches this limit.
```json
{
    "match_method": "OR",
    "match": {
        "not_used": {
            "match_method": "AND",
            "match": {
                "hascolor": true,
                "colorcapabilities": 0
            }
        },
        "not_used_again_but_different": {
            "match": {
                "type": "Color temperature light",
                "swversion" : "2.0.029"
            }
        }
    }
}
```
This will result to `(hascolor === true && colorcapabilities === 0)||(type === "Color temperature light" && swversion === "2.0.029")` in javascript.

#### Date compares
One of the options can be omitted.
* `after` the device value should be after or equal to the date set.
* `before` the device value should be before or equal to the date set.

If booth settings set, he need to match all.

The value can be anything supported by [Date.parse](https://www.w3schools.com/jsref/jsref_parse.asp).
```json
{
    "match": {
        "lastseen": {
            "type":"date",
            "after":"2021-02-27T18:30Z",
            "before":"2021-02-27T19:30Z"
        }
    }
}
```
#### Complex compare

* `convertTo` a value type to convert the value, can be `boolean`, `number`, `bigint`, `float`, `string`, `date`, `version`.
* `convertLeft` boolean, if you don't want to convert the device value set false. By default : true.
* `convertRight` boolean, if you don't want to convert the query value set false. By default : false.
* `operator` the operator, can be  `===`, `!==`, `==`, `!=`, `>`, `>=`, `<`, `<=`.
* `value` A value to compare to.

##### Notes

* The `convertTo` will used on left side by default. Check `convertLeft` and `convertRight`.
* The `convertTo` `date` will use the method Date.parse.
* The `convertTo` `version` will use the method [node-version-compare](https://www.npmjs.com/package/node-version-compare).
* Try avoiding the operator `==` and `!=` because this may cause unexpected [type coercion](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Equality_comparisons_and_sameness).

The comparaison is done in the order `device` `operator` `value`. Ex : `ctmax > 65000`;

```json
{
    "match": {
        "ctmax": {
            "type": "compare",
            "convertTo": "number",
            "convertRight": true,
            "operator": ">",
            "value": "65000"
        }
    }
}
```

#### Regex compares
The regex will be compared to the device value with [match](https://www.w3schools.com/jsref/jsref_match.asp) method.

* `regex` can be any value accepted by [RegExp constructor](https://www.w3schools.com/jsref/jsref_regexp_constructor.asp).
* `flag` will be the second argument of [RegExp constructor](https://www.w3schools.com/jsref/jsref_regexp_constructor.asp).

```json
{
    "match": {
        "modelid": {
            "type": "regex",
            "regex": "(.*)bulb E27(.*)",
            "flag": "g"
        }
    }
}
```

## Special cases

### Empty queries

This query will not match any devices
```json
{}
```

### All device query

This query will match all devices
```json
{
    "match": "all"
}
```