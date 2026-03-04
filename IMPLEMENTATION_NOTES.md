# Implementation: Nested Structure for DictField with Serializer Children

## Problem Statement

When using Django REST Framework's metadata API (OPTIONS requests), `DictField` instances with `Serializer` children were not showing the nested structure of the child serializer's fields. This caused issues when trying to map complex data types like:

- Currency objects (with `type` and `value` fields)
- Phone numbers (with `code` and `number` fields)
- Other compound data types

### Example Error

```
Cannot deserialize instance of currency from VALUE_STRING value {"type":"USD","value":500}
```

This error occurred because the field mapping UI didn't show the nested structure, so users couldn't properly select individual sub-fields like `value` or `type`.

## Solution

Updated `rest_framework/metadata.py` in the `SimpleMetadata.get_field_info()` method to detect when a field's child is a `Serializer` instance and treat it as a nested object.

### Code Changes

**File: `rest_framework/metadata.py`**

Changed the child handling logic (lines 135-146) to:

```python
if getattr(field, 'child', None):
    # If the child is a Serializer (has fields), treat it as a nested object
    # This handles cases like DictField(child=SomeSerializer()) where we want
    # to show the structure of the serializer fields (e.g., currency objects,
    # phone numbers with country codes, etc.)
    child = field.child
    if isinstance(child, serializers.Serializer):
        field_info['children'] = self.get_serializer_info(child)
    else:
        field_info['child'] = self.get_field_info(child)
elif getattr(field, 'fields', None):
    field_info['children'] = self.get_serializer_info(field)
```

### Behavior

**Before:**
- `DictField(child=CurrencySerializer())` would show:
  ```json
  {
    "type": "nested object",
    "child": {
      "type": "nested object",
      "required": true
    }
  }
  ```

**After:**
- `DictField(child=CurrencySerializer())` now shows:
  ```json
  {
    "type": "nested object",
    "children": {
      "type": {
        "type": "string",
        "required": true,
        "label": "Type",
        "help_text": "Currency code (e.g., USD, EUR)"
      },
      "value": {
        "type": "decimal",
        "required": true,
        "label": "Value",
        "help_text": "Amount in the specified currency"
      }
    }
  }
  ```

## Use Cases

### Currency Objects

```python
class CurrencySerializer(serializers.Serializer):
    type = serializers.CharField(max_length=3, help_text='Currency code')
    value = serializers.DecimalField(max_digits=10, decimal_places=2)

class DealSerializer(serializers.Serializer):
    # Now shows nested structure with 'type' and 'value' fields
    amount = serializers.DictField(child=CurrencySerializer())
```

### Phone Numbers

```python
class PhoneSerializer(serializers.Serializer):
    code = serializers.CharField(max_length=5, help_text='Country code')
    number = serializers.CharField(max_length=15)

class ContactSerializer(serializers.Serializer):
    # Now shows nested structure with 'code' and 'number' fields
    phones = serializers.DictField(child=PhoneSerializer())
```

## Testing

Added comprehensive test case in `tests/test_metadata.py`:
- `test_dict_field_with_serializer_child_shows_nested_structure()`

This test verifies that:
1. `DictField` with `Serializer` child shows `children` structure
2. Each child field has proper type, required, and help_text metadata
3. The structure matches the format used by regular nested serializers

## Backward Compatibility

This change is fully backward compatible:
- `DictField` with simple field children (e.g., `CharField`, `IntegerField`) continue to work as before, showing `child` metadata
- Only `DictField` with `Serializer` children get the new behavior
- The metadata format matches existing patterns for nested serializers

## Benefits

1. **Better UI/UX**: Field mapping interfaces can now show the full structure of complex types
2. **Clearer Documentation**: API documentation via OPTIONS requests is more detailed
3. **Fewer Errors**: Users can select the correct sub-fields, avoiding serialization errors
4. **Consistency**: `DictField(child=Serializer())` now behaves similarly to nested `Serializer` fields

## Related Slack Discussion

From #reverse-sync-alerts-prod (March 3-4, 2026):
- Issue: MinCommitmentAmount field causing deserialization errors
- Root cause: Currency object representation not showing nested structure
- Solution preference: Option 1 - Show further nesting for complex data types
