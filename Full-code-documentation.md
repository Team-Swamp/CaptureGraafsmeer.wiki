This is a wiki page with the full documentation of every piece of code. Any class can be found here.


# Enum extensions
This is a static class that improve the usage of enum with custom attributes.
>Write by Bas

## Usage
> Every method it public.

| Methods | Return | Description |
| ---------|----------|----------|
| `GetString(Enum)` | `string` | Get the string of an enum type. If not existing returns empty string |
| `GetChar(Enum)` | `char` | Get the char of an enum type. If not existing returns empty char ('\0') |
| `GetVector2(Enum)` | `Vector2` | Get the Vector2 of an enum type. If not existing returns vector2.zero |
| `GetVector3(Enum)` | `Vector3` | Get the Vector3 of an enum type. If not existing returns vector3.zero |
| `GetRandomEnumValue` | `T` |  Retrieves a random enum value of the specified type. Returns a random enum value of type T |

<details>
  <summary>Vector3 use case</summary>
  
  <p>Vector 3 attributes</p>

  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/052f84d0-f279-41da-afa6-082024da90d4)<br>
  <p>Enum with Vector3</p>

  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/2e16891d-bc5f-419e-9c76-a5b76c15f622)<br>
  <p>Using the enums Vector3</p>

  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/99e0b943-8f86-4ae7-be37-54e3c1a74158)
</details>

<details>
  <summary>GetRandomEnumValue use case</summary>
  
  ![image](https://github.com/Team-Swamp/Project-VooDoo/assets/70578065/f9b569e6-b33a-45a2-bccb-c7dd38cdf095)
</details>

## Source
### Static class
[EnumExtensions.cs](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Extensions/EnumExtensions.cs)

### Attributes
1. [CharValue](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Attributes/CharValue.cs)
2. [StringValue](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Attributes/StringValue.cs)
3. [Vector2Value](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Attributes/Vector2Value.cs)
4. [Vector3Value](https://github.com/Team-Swamp/IceBites/blob/develop/Assets/Scripts/Framework/Attributes/Vector3Value.cs)