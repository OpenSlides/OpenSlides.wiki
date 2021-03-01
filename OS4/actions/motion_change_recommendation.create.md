## Payload
```
{
// Required
    line_from: number;
    line_to: number;
    text: HTML;
    motion_id: Id;

// Optional
    rejected: boolean;
    internal: boolean;
    type: string;
    other_description: string;
}
```

## Action

Creates a new motion change recommendation. The `creation_time` must be set to the current time. `line_to` must be >= `line_from`. It must be checked, that there are no other change recommendation for the motions, that collide with the change recommendation to create.

Two change recommendations are *disjunct*, if the intervals given by `line_from` and `line_to` are not overlapping. Given two change recommendations `a` and `b`: They are disjunct, if one of these conditions is true:
- `a.from_line` < `b.from_line` and `a.to_line` <= `b.from_line`
- `a.line_from` >= `b.line_to` and `a.line_to` > `b.line_to`

Two change recommendations are *colliding* if they are not disjunct.

## Permissions

The request user needs `motion.can_manage`.
