### Includes changes of feature branch `los-extension`!

Internal action.

## Payload


```js
{
    id: Id;  // required
    current_start_time: Id | null;
    spoken_time: int;
}
```

## Action

`spoken_time` is substracted from `structure_level_list_of_speakers/remaining_time`.
