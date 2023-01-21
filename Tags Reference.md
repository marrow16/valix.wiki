When building validators from structs, Valix can read the special `v8n` tags on struct fields

```go
type Example struct {
	Field string `v8n:"token[,token, ...]"`
}
```
where the tokens correspond to various property validation options - as listed here:

<table>
  <thead>
    <tr>
      <th width="33%">Token</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>&amp;<em>constraint-name</em>{<em>fields...</em>}</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.constraint">[Full reference]</a>
        Adds a constraint to the property (shorthand way of specifying constraint without <code>constraint:</code> or <code>constraints:[]</code> prefix)
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>&amp;[<em>condition</em>,...]<em>constraint-name</em>{<em>fields...</em>}</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.constraint">[Full reference]</a>
        Adds a conditional constraint to the property - the constraint is only checked when the condition(s) are met
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>&amp;&lt;<em>expr</em>&gt;<em>constraint-name</em>{<em>fields...</em>}</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.constraint">[Full reference]</a>
        Adds a conditional constraint to the property - the constraint is only checked when the <code>expr</code> evaluates to true
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>constraint:<em>constraint-name</em>{<em>fields...</em>}</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.constraint">[Full reference]</a>
        Adds a constraint to the property (this token can be specified multiple times within the <code>v8n</code> tag.
        The <code>constraint-name</code> must be a Valix common constraint or a previously registered constraint.
        The constraint `fields` can optionally be set.
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>constraints:[<em>constraint-name</em>{},...]</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.constraint">[Full reference]</a>
        Adds multiple constraints to the property
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>mandatory</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.mandatory">[Full reference]</a>
        Specifies the property must be present
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>mandatory:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>mandatory:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.mandatory">[Full reference]</a>
        Specifies the property must be present under specified conditions
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>notNull</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.notNull">[Full reference]</a>
        Specifies the value for the property cannot be null
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>nullable</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.nullable">[Full reference]</a>
        Specifies the value for the property can be null (<em>opposite of <code>notNull</code></em>)
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>only</code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>only:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>only:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.only">[Full reference]</a>
        Specifies that the property must not be present with other properties 
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>optional</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.optional">[Full reference]</a>
        Specifies the property does not have to be present (<em>opposite of <code>mandatory</code></em>)
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>order:<em>n</em></code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.order">[Full reference]</a>
        Specifies the order in which the property should be validated<br>
        If any of the properties have a non-zero order set - all properties are checked in order (by order and then name)
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>required</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.required">[Full reference]</a>
        <em>same as <code>mandatory</code></em>
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>required:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>required:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.required">[Full reference]</a>
        <em>same as <code>mandatory:condition</code></em>
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>required_with:<em>expr</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>+:<em>expr</em></code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.required_with">[Full reference]</a>
        Specifies the property is required according to the presence/non-presence of other properties (as determined by the <code>expr</code>)<br>
        You can also control the violation message used when the property is required but missing using a <code>required_with_msg:</code> or <code>+msg:</code> tag token
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>stop_on_first</code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>stop1st</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.stop_on_first">[Full reference]</a>
        Specifies that property validation should stop at the first constraint violation found<br>
        <em>Note: This would be the equivalent of setting <code>Stop</code> on each constraint</em>
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>type:<em>type</em></code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.type">[Full reference]</a>
        Specifies (overrides) the type expected for the JSON property value<br>
        Where <code>type</code> must be one of (case-insensitive):<br>
        &nbsp;&nbsp;&nbsp;<code>string</code>, <code>number</code>, <code>integer</code>, <code>boolean</code>, <code>object</code>, <code>array</code>, <code>datetime</code> or <code>any</code>
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>unwanted:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>unwanted:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.unwanted">[Full reference]</a>
        Adds unwanted condition(s) for the property - where <code>condition</code> is a condition token (that may have been set during validation)<br>
        If the unwanted condition(s) is met but the property is present then this is a validation violation
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>unwanted_with:<em>expr</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>-:<em>expr</em></code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.unwanted_with">[Full reference]</a>
        Specifies the property is unwanted according to the presence/non-presence of other properties (as determined by the <code>expr</code>)<br>
        You can also control the violation message used when the property is present but unwanted using an <code>unwanted_with_msg:</code> or <code>-msg:</code> tag token
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>when:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>when:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.when">[Full reference]</a>
        Adds when condition(s) for the property - where <code>condition</code> is a condition token (that may have been set during validation)<br>
        The property is only validated when these conditions are met
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>obj.constraint:<em>constraint-name</em>{<em>fields...</em>}</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.obj.constraint">[Full reference]</a>
        Sets a constraint on an entire object or array
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>obj.ignoreUnknownProperties</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.obj.ignoreUnknownProperties">[Full reference]</a>
        Sets an object (or array of objects) to ignore unknown properties (ignoring unknown properties means that the validator will not fail if an unknown property is found)
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>obj.ordered</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.obj.ordered">[Full reference]</a>
        Sets the object validator to check properties in order
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td><code>obj.unknownProperties:true|false</code></td>
      <td>
        <a href="/marrow16/valix/wiki/tags.obj.unknownProperties">[Full reference]</a>
        Sets whether an object is to allow/ignore (<code>true</code>) or disallow (<code>false</code>) unknown properties
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>obj.when:<em>condition</em></code><br>
        &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<em>or</em><br>
        <code>obj.when:[<em>condition</em>,...]</code>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.obj.when">[Full reference]</a>
        Adds when condition(s) for the object or array - where <code>condition</code> is a condition token (that may have been set during validation)<br>
        The object/array is only validated when these conditions are met
      </td>
    </tr>
    <tr></tr>
    <tr>
      <td>
        <code>arr.allowNulls</code><br>
      </td>
      <td>
        <a href="/marrow16/valix/wiki/tags.arr.allowNulls">[Full reference]</a>
        For array (slice) fields, specifies that array elements can be null
      </td>
    </tr>
  </tbody>
</table>
