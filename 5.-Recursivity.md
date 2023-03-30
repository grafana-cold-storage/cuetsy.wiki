Cuetsy allows structural cycles based on the same rules than [Cuelang](https://cuelang.org/docs/references/spec/#structural-cycles). In summary, all values should have a "stop" condition to be a valid cue schema. 

<table>
<tr><th>CUE</th><th>TypeScript</th></tr>
<tr>
<td>

```cue
Recursive: {
  simpleNode:    null | Recursive
  list:          [...Recursive]
  map:           [string]: Recursive
  optionalNode?: Recursive
} @cuetsy(kind="interface")
```

</td>
<td>

```typescript
export interface Recursive {
  list: Array<Recursive>;
  map: Record<string, Recursive>;
  optionalNode?: Recursive;
  simpleNode: Recursive;
}
```

</td>
</tr>
</table>

In the example, `simpleNode` is a union with a `null` value that it's necessary to add to have the stop condition. Otherwise, cue fails in the validation step.

Lists, maps and optionals could be null by default and its why `null` isn't necessary here.