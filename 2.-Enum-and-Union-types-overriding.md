Cuetsy allows to override parent values when we are extending the interfaces.

* You can override a union type value with another different as long it belongs to the parent union type.
* You can set a value from the parent type.
* You can set a default value from the parent type.  

## Union type overriding

<table>
<tr><th>CUE</th><th>TypeScript</th></tr>
<tr>
<td>

```cue
UnionType:         "a" | "b" | "c"             @cuetsy(kind="type")
ExtendedUnionType: "d" | "e" | "f" | UnionType @cuetsy(kind="type")

Parent: {
  defaultValue:     ExtendedUnionType
  myUnionType:      ExtendedUnionType
  myUnionTypeValue: ExtendedUnionType
} @cuetsy(kind="interface")

Interface: {
  Parent
  defaultValue:     ExtendedUnionType & (*"e" | _)
  myUnionType:      UnionType
  myUnionTypeValue: ExtendedUnionType & "e"
} @cuetsy(kind="interface")

```

</td>
<td>

```typescript
export type UnionType = ('a' | 'b' | 'c');
export type ExtendedUnionType = ('d' | 'e' | 'f' | UnionType);

export interface Parent {
  defaultValue:     ExtendedUnionType;
  myUnionType:      ExtendedUnionType;
  myUnionTypeValue: ExtendedUnionType;
}

export interface Interface {
  defaultValue:     UnionType;
  myUnionType:      UnionType;
  myUnionTypeValue: 'e';
}

export const defaultInterface = {
  defaultValue: 'e',
};
```

</td>
</tr>
</table>

## Enum type overriding

<table>
<tr><th>CUE</th><th>TypeScript</th></tr>
<tr>
<td>

```cue
Enum: "a" | "b" | "c" @cuetsy(kind="enum")

Parent: {
  defaultValue: Enum
  enumValue:    Enum
} @cuetsy(kind="interface")

Interface: {
  Parent
  defaultValue: Enum & (*"a" | _)
  enumValue:    Enum & "a"
} @cuetsy(kind="interface")

```

</td>
<td>

```typescript
export enum Enum {
  A = 'a',
  B = 'b',
  C = 'c',
}

export interface Parent {
  defaultValue: Enum;
  enumValue:    Enum;
}

export interface Interface {
  defaultValue: Enum;
  enumValue:    Enum.A;
}

export const defaultInterface = {
  defaultValue: Enum.A,
};
```

</td>
</tr>
</table>