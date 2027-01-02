# Daily Dev Log

A running log of daily dev tips, auto-updated by GitHub Actions.

## 2026-07-31

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-08-01

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-08-02

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-08-02

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-08-03

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-08-04

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-08-05

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-08-06

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-08-07

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-08-08

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-08-09

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-08-10

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-08-11

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-08-12

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-08-13

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-08-14

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-08-15

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-08-16

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-08-17

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-08-18

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-08-19

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-08-20

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-08-21

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-08-22

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-08-23

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-08-24

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-08-25

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-08-26

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-08-27

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-08-28

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-08-29

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-08-30

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-08-31

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-09-01

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-09-02

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-09-03

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-09-04

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-09-05

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-09-06

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-09-07

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-09-08

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-09-09

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-09-10

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-09-11

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-09-12

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-09-13

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-09-14

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-09-15

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-09-16

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-09-17

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-09-18

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-09-19

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-09-20

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-09-21

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-09-22

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-09-23

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-09-24

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-09-25

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-09-26

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-09-27

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-09-28

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-09-29

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-09-30

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-10-01

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-10-02

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-10-03

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-10-04

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-10-05

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-10-06

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-10-07

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-10-08

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-10-09

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-10-10

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-10-11

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-10-12

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-10-13

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-10-14

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-10-15

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-10-16

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-10-17

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-10-18

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-10-19

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-10-20

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-10-21

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-10-22

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-10-23

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-10-24

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-10-25

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-10-26

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-10-27

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-10-28

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-10-29

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-10-30

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-10-31

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-11-01

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-11-02

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-11-03

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-11-04

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-11-05

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-11-06

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-11-07

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-11-08

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-11-09

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-11-10

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-11-11

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-11-12

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-11-13

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-11-14

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-11-15

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-11-16

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-11-17

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-11-18

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-11-19

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-11-20

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-11-21

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-11-22

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-11-23

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-11-24

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-11-25

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-11-26

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-11-27

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-11-28

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-11-29

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-11-30

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-12-01

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-12-03

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-12-04

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-12-05

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-12-06

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-12-07

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-12-08

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-12-09

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2026-12-10

Git: `git bisect` is faster than manually hunting for which commit introduced a bug.

## 2026-12-11

React: useEffect cleanup runs before the next effect AND on unmount — don't forget the first case.

## 2026-12-12

MUI DataGrid: virtualization means offscreen rows aren't in the DOM — don't rely on querySelector for rows.

## 2026-12-13

JS: Array.prototype.at(-1) is a clean alternative to arr[arr.length - 1].

## 2026-12-14

Design systems: define spacing/color tokens once — hardcoded values are the first thing that drifts.

## 2026-12-15

React: derived state belongs in render, not in useEffect + setState — it just costs an extra render.

## 2026-12-16

React/MUI patterns: leverage the power of these libraries to build more maintainable and performant UIs.

## 2026-12-17

PWA: Progressive Web Apps can be installed on mobile devices and desktops, providing a native-like experience.

## 2026-12-18

React: useMemo only helps if the computation is actually expensive — measure before reaching for it.

## 2026-12-19

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2026-12-20

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.

## 2026-12-21

React Native: FlatList's getItemLayout avoids expensive layout measurement for fixed-height rows.

## 2026-12-22

JS: structuredClone() is now widely supported and beats JSON.parse(JSON.stringify()) for deep clones.

## 2026-12-23

MUI: theme.palette.mode-aware components should read from useTheme(), not hardcode hex values.

## 2026-12-24

TypeScript: prefer `satisfies` over type assertions when you want inference AND type checking.

## 2026-12-25

React: keys should be stable and unique — array index keys break state when list order changes.

## 2026-12-26

CSS: `gap` works in flexbox now, not just grid — no more margin-hack spacing between items.

## 2026-12-27

Firebase: Firestore listeners leak if not unsubscribed on unmount — always return the cleanup function.

## 2026-12-28

Node: `Promise.allSettled` is safer than `Promise.all` when you don't want one rejection to kill the batch.

## 2026-12-29

React: Context re-renders every consumer on change — split contexts by update frequency.

## 2026-12-30

Expo: expo-notifications requires a physical device for push testing — simulators won't receive them.

## 2026-12-31

Accessibility: focus outlines exist for a reason — hide them only if you provide an alternative focus style.

## 2027-01-01

MUI: sx prop values re-create objects on every render; use styled() for anything performance-sensitive.

## 2027-01-02

Git: `git commit --fixup` + `git rebase -i --autosquash` keeps history clean when fixing earlier commits.
