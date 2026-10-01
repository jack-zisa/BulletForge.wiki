# Simple Example

```json
{
  "attacks": [
    {
      "arc_gap": 12.5,
      "bullet_id": 0,
      "bullet_count": 2
    },
    {
      "arc_gap": 5.0,
      "angle_offset": 120.0,
      "bullet_id": 1,
      "bullet_count": 2
    },
    {
      "arc_gap": 30.0,
      "angle_offset": 240.0,
      "bullet_id": 2,
      "attack_speed": 500,
      "bullet_count": 2
    }
  ],
  "bullets": [
    {},
    {
      "lifetime": 500.0,
      "velocity": [
        500.0,
        0.0
      ]
    },
    {
      "lifetime": 5000.0,
      "velocity": [
        25.0,
        0.0
      ]
    }
  ]
}
```

Let's break this JSON file down section by section.

```json
"attacks": [
```

The `"attacks"` key defines every attack that will be run.

```json
{
  "arc_gap": 30.0,
  "angle_offset": 240.0,
  "bullet_id": 2,
  "attack_speed": 500,
  "bullet_count": 2
}
```

This defines an attack.
* `"arc_gap"` defines the angle distance between bullets, if `"bullet_count"` > 0.
* `"angle_offset"` defines the flat angle to add to each bullet. Setting this to `180` results in bullets firing backwards.
* `"bullet_id"` defines the index of the bullet to fire.
* `"attack_speed"` defines how fast the attack fires in milliseconds.
* `"bullet_count"` defines the number of bullets to fire.

```json
"bullets": [
```

The `"bullets"` key defines the bullet dictionary that an attack references via the `"bullet_id"` field.

```json
{},
```

This empty object lets us know there *is* a bullet there, but it has default properties.

```json
{
  "lifetime": 500.0,
  "velocity": [
    500.0,
    0.0
  ]
}
```

This defines a bullet.
* `"lifetime"` defines how long the bullet stays alive in milliseconds.
* `"velocity"` defines the x/y speed to apply to the bullet.

# Bullet Group Example

```json
{
  "attacks": [
    {
      "arc_gap": 12.5,
      "bullet_id": 0,
      "attack_speed": 1000
    },
    {
      "arc_gap": 5.0,
      "angle_offset": 120.0,
      "bullet_id": 1,
      "bullet_count": 6
    },
    {
      "arc_gap": 20.0,
      "angle_offset": 240.0,
      "bullet_id": 2,
      "attack_speed": 500,
      "bullet_count": 6
    }
  ],
  "bullets": [
    {
      "lifetime": 2500.0,
      "rotation": 200.0,
      "children": [
        {
          "offset": {
            "offset": [
              10.0,
              10.0
            ]
          },
          "bullet": {
            "lifetime": 2500.0
          }
        },
        {
          "offset": {
            "offset": [
              10.0,
              -10.0
            ]
          },
          "bullet": {
            "lifetime": 2500.0
          }
        },
        {
          "offset": {
            "offset": [
              -10.0,
              10.0
            ]
          },
          "bullet": {
            "lifetime": 2500.0
          }
        },
        {
          "offset": {
            "offset": [
              -10.0,
              -10.0
            ]
          },
          "bullet": {
            "lifetime": 2500.0
          }
        }
      ],
      "type": "group"
    },
    {
      "lifetime": 500.0,
      "velocity": [
        500.0,
        0.0
      ],
      "type": "single"
    },
    {
      "lifetime": 5000.0,
      "velocity": [
        25.0,
        0.0
      ],
      "type": "single"
    }
  ]
}
```

Let's break this one down, ignoring what we have already covered.

```json
{
  "lifetime": 2500.0,
  "rotation": 200.0,
  "children": [
	{
	  "offset": {
		"offset": [
		  10.0,
		  10.0
		]
	  },
	  "bullet": {
		"lifetime": 2500.0
	  }
	},
	{
	  "offset": {
		"offset": [
		  10.0,
		  -10.0
		]
	  },
	  "bullet": {
		"lifetime": 2500.0
	  }
	},
	{
	  "offset": {
		"offset": [
		  -10.0,
		  10.0
		]
	  },
	  "bullet": {
		"lifetime": 2500.0
	  }
	},
	{
	  "offset": {
		"offset": [
		  -10.0,
		  -10.0
		]
	  },
	  "bullet": {
		"lifetime": 2500.0
	  }
	}
  ],
  "type": "group"
}
```

You'll notice in this example the ```"type"``` is ```"group"```. This tells us that a bullet group must be created to manage its children. Children of the group will be offset by the desired amount. Children can also be a group, so they are infinitely nestable!
* ```"children"``` defines the nodes that this group will manage.
* ```"offset"``` defines the x/y distance from the group's position the child should maintain.