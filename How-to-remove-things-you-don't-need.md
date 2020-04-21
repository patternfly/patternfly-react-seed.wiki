To remove react-axe

* `npm uninstall react-axe`
* delete these lines https://github.com/patternfly/patternfly-react-seed/blob/master/src/index.tsx#L5-L17

To remove webpack-bundle-analyzer
* `npm uninstall webpack-bundle-analyzer`
* delete this line https://github.com/patternfly/patternfly-react-seed/blob/master/package.json#L20

To remove storybook
* `npm uninstall @storybook/addon-actions @storybook/addon-info @storybook/addon-links @storybook/addons @storybook/react react-docgen-typescript-loader`
* `rm -r ./.storybook/`
* delete these lines https://github.com/patternfly/patternfly-react-seed/blob/master/package.json#L22-L23