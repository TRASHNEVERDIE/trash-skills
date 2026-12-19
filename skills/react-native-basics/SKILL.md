---
name: react-native-basics
description: Build React Native apps with navigation, native components, and API data handling.
---

# React Native Basics

## When to use

- Starting a cross-platform app with React Native, usually via Expo.
- Building screens, navigation stacks, and tab layouts.
- Styling with StyleSheet and handling different screen sizes.
- Fetching APIs, storing data locally, and managing app state.
- Debugging native build, permission, or performance issues.

## Workflow

1. Start with Expo (`npx create-expo-app`) unless you need custom native code immediately; confirm the app runs on a device or emulator.
2. Structure the project by feature: screens, components, hooks, services, and navigation in separate folders.
3. Use React Navigation (stack + tabs) and type your route params if using TypeScript.
4. Build UI from core components (`View`, `Text`, `Pressable`, `FlatList`); use `FlatList` with `keyExtractor` for any long list.
5. Style with `StyleSheet.create`, flexbox layout, and safe-area insets; test on both a small Android phone and a large iPhone size.
6. Fetch data with `fetch` or a query library (TanStack Query) that caches, retries, and exposes loading/error states.
7. Persist small data with AsyncStorage or MMKV; store tokens in secure storage (Expo SecureStore / Keychain), never plain AsyncStorage.
8. Request permissions (camera, location, notifications) at the moment of use with a clear explanation, and handle denial gracefully.
9. Keep secrets on your server; anything bundled in the app (including `EXPO_PUBLIC_` variables) is extractable by users.
10. Test on real devices, profile list scrolling, then build with EAS or native toolchains for store submission.

```tsx
import { FlatList, Pressable, StyleSheet, Text, View } from "react-native";
import { useQuery } from "@tanstack/react-query";

type Todo = { id: string; title: string };

async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch("https://api.example.com/todos");
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

export function TodoScreen({ navigation }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["todos"],
    queryFn: fetchTodos,
  });
  if (isLoading) return <Text style={styles.pad}>Loading…</Text>;
  if (error) return <Text style={styles.pad}>Failed to load.</Text>;
  return (
    <FlatList
      data={data}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => (
        <Pressable onPress={() => navigation.navigate("Todo", { id: item.id })}>
          <View style={styles.row}>
            <Text>{item.title}</Text>
          </View>
        </Pressable>
      )}
    />
  );
}

const styles = StyleSheet.create({
  pad: { padding: 16 },
  row: { padding: 16, borderBottomWidth: 1, borderColor: "#e5e7eb" },
});
```

## Quality checks

- [ ] App runs on both iOS and Android, or platform gaps are documented.
- [ ] Lists use `FlatList` with stable keys and scroll smoothly.
- [ ] Loading, error, and empty states exist for network screens.
- [ ] Tokens are in secure storage; no private keys in the bundle.
- [ ] Permissions are requested in context and denial is handled.
- [ ] Release build tested on a physical device before submission.

## Pitfalls

- Rendering long lists with `ScrollView` + `map`, killing performance and memory.
- Storing auth tokens in plain AsyncStorage.
- Assuming web CSS behaviour; React Native flexbox and units differ.
- Ignoring safe areas, notches, and Android back-button behaviour.
- Embedding private API keys as public environment variables.
- Testing only on a simulator and missing real-device permission flows.
