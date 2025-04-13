## Signature Semantics

[Official Docs](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-semantics)

> NOTE: semantic names can be arbitrary, but there are some defaults

| name | type |
| :--- | :--- |
| `SV_Coverage` | `uint` |
| `BINORMAL` | `float4` |
| `NORMAL` | `float4` |
| `POSITION` | `float4` |
| `TANGENT` | `float4` |
| `TEXCOORD` | `float4` |


## Resource Binding

> NOTE: "Struct" is a ConstBuffer, substitute in `ResourceBinding.name`
> NOTE: `DCL_*` instructions are more important for type definitions

| type | return type | dimension | flags | hlsl type | register letter |
| ---: | ----------: | --------: | ----: | :-------- | :-------------- |
| 0 | 0 |  0 |   | `cbuffer Struct` | b |
| 2 | 4 |  1 |   | `Buffer<uint>` | t |
| 2 | 4 |  4 |   | `Texture2D<uint>` | t |
| 2 | 5 |  4 |   | `Texture2D<float4>` | t |
| 2 | 5 |  5 |   | `Texture2DArray<float2>` | t |
| 2 | 5 | 10 |   | `TextureCubeArray<float4>` | t |
| 3 | 0 |  0 | 1 | `SamplerState` | s |
| 3 | 0 |  0 | 3 | `SamplerComparisonState` | s |
| 5 | 6 |  1 |   | `StructuredBuffer<Struct>` | t |

### Guessing at Enums

```python
class ReturnType(enum.Enum):
    NONE = 0  # cbuffer / Sampler
    UINT = 4
    FLOAT = 5  # dimension=4: Texture2D<float4>
```

```python
class Type(enum.Enum):
    CONST_BUFFER = 0
    ARRAY = 2  # Buffer<> / Texture2D<>
```


## `DCL_*` Instructions

> TODO:
