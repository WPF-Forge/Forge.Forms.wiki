## `AddActionContext`

```csharp
public class Forge.Forms.Collections.Interfaces.AddActionContext
    : IAddActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 


## `IAddActionContext`

```csharp
public interface Forge.Forms.Collections.Interfaces.IAddActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 


## `IAddActionInterceptor`

```csharp
public interface Forge.Forms.Collections.Interfaces.IAddActionInterceptor

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IAddActionContext` | Intercept(`IAddActionContext` modelContext) |  | 


## `IRemoveActionContext`

```csharp
public interface Forge.Forms.Collections.Interfaces.IRemoveActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | OldModel |  | 


## `IRemoveActionInterceptor`

```csharp
public interface Forge.Forms.Collections.Interfaces.IRemoveActionInterceptor

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Intercept(`IRemoveActionContext` modelContext) |  | 


## `IUpdateActionContext`

```csharp
public interface Forge.Forms.Collections.Interfaces.IUpdateActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 
| `Object` | OldModel |  | 


## `IUpdateActionInterceptor`

```csharp
public interface Forge.Forms.Collections.Interfaces.IUpdateActionInterceptor

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IUpdateActionContext` | Intercept(`IUpdateActionContext` modelContext) |  | 


## `RemoveActionContext`

```csharp
public class Forge.Forms.Collections.Interfaces.RemoveActionContext
    : IRemoveActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | OldModel |  | 


## `UpdateActionContext`

```csharp
public class Forge.Forms.Collections.Interfaces.UpdateActionContext
    : IUpdateActionContext

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | NewModel |  | 
| `Object` | OldModel |  | 


