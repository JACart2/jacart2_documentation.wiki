Below are some guidelines to adhere to so that we can ensure a consistent codebase that follows best practices.

# CSS Modules

> TLDR; Follow steps under [Usage](#usage) to import CSS modules, use `camelCase` for class and ID names

When importing a `.css` file like `import 'styles.css'` these styles are applied globally, meaning any component (even those that don't import that CSS file) will have those styles applied to itself.

**_We want to avoid this_** because it can lead to components accidentally being given styles that become hard to track down.

To fix this, we use **CSS Modules** to apply styles only to the components they are assigned to.

## Usage

When creating a CSS file, if you want those styles to be scoped you will follow these steps:

1. Name the file `*****.module.css`
2. Import styles into your component using `import styles from '*****.module.css'`
3. Use class and id names like `className={styles.className}` or `id={styles.idName}`

If these steps are followed, when the project is built any scoped classes will have random characters appended to them so that they only apply to the component that you specifically imported those styles into.

## Caveats

Since we are now treating styles like a Typescript object, we will need to **_use camelCase instead of kebab-case_** for class/id names. This breaks the typical naming convention for CSS identifiers, but is [recommended](https://github.com/css-modules/css-modules/blob/master/docs/naming.md) when using CSS modules.