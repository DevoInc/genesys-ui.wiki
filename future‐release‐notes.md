Split `@devoinc/genesys-ui-form` package to `@devoinc/genesys-ui` package, and two new ones:
- `@devoinc/genesys-ui-color` for the ColorPicker
- `@devoinc/genesys-ui-upload` for the UploadFiles

So the references on the code should change to one of these packages.

For example:

**From**

```tsx
import { ColorPicker, UploadFiles, Input } from '@devoinc/genesys-ui-form';
```

**To**

```tsx
import { ColorPicker } from '@devoinc/genesys-ui-color';
import { UploadFiles } from '@devoinc/genesys-ui-upload';
import { Input } from '@devoinc/genesys-ui';
```