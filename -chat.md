components/chat/chat-ui.tsx

```js
import { getMessagesByChatId } from "@/db/messages"
  const fetchMessages = async () => {
    const fetchedMessages = await getMessagesByChatId(params.chatid as string)
```

db/messages.ts

```js
import { supabase } from "@/lib/supabase/browser-client"
export const getMessagesByChatId = async (chatId: string) => {
  const { data: messages } = await supabase
    .from("messages")
    .select("*")
    .eq("chat_id", chatId)

  if (!messages) {
    throw new Error("Messages not found")
  }

  return messages
}
```

/lib/supabase/browser-client

```js
import { Database } from "@/supabase/types"
import { createBrowserClient } from "@supabase/ssr"

export const supabase = createBrowserClient<Database>(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)
```