### Imports

```python
from __future__ import annotations
from typing import Final
from homeassistant.core import HomeAssistant
from homeassistant.helpers.typing import ConfigType
from homeassistant.helpers.entity_platform import AddEntitiesCallback
from homeassistant.helpers.service import ServiceCall
from homeassistant.config_entries import ConfigEntry
```

### PLATFORM_SCHEMA

```python
PLATFORM_SCHEMA as PARENT_PLATFORM_SCHEMA
```

### Hints
* type empty variable init
  * `my_list: list[str] = []`
  * `my_dict: dict[str, str] = {}`
* annotated types as precise as possible
  * Bad: `my_dict: dict = {...}`
  * Good: `my_dict: dict[str, str] = {...}`
* avoid `Any` as much as possible
  * Bad: `my_dict: dict[str, Any] = {...}`
  * Good: `my_dict: dict[str, str] = {...}`
  * Bad: `my_var: Any | None = None`
  * Good: `my_var: str | None = None`

### Troubleshooting
* https://github.com/home-assistant/core/pull/50999#discussion_r637578803
> You can insert `reveal_type(variable)` calls inside the code and mypy will print current type, no extra imports required. Don't forget to clean it up because this function only exists when running mypy.