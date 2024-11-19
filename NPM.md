[sonner](https://www.npmjs.com/package/sonner)

components/utility/profile-settings.tsx

```js
import { toast } from "sonner"

const handleSave = async () => {
  toast.success("Profile updated!")
  setIsOpen(false)
}
```