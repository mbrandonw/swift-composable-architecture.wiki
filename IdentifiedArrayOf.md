# IdentifiedArrayOf

A convenience type to specify an `IdentifiedArray` by an identifiable element.

``` swift
public typealias IdentifiedArrayOf<Element> = IdentifiedArray<Element.ID, Element> where Element: Identifiable
```
