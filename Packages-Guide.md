# Packages
本頁維護此 repo 有使用到的 packages，其用法、設定與使用情境等，協助開發者快速熟悉其使用方式與使用目的。

# Nuxt
## [@nuxtjs/google-analytics](https://github.com/nuxt-community/analytics-module)
WIP
## [@nuxtjs/axios](https://github.com/nuxt-community/axios-module)
WIP
## [@nuxtjs/style-resources](https://github.com/nuxt-community/style-resources-module)
WIP

# Jest
## [jest-transform-stub](https://github.com/eddyerburgh/jest-transform-stub)
- 目的：替代 component 中的 assets（如 images）。
- 使用原因：Jest 測試環境中的 Vue Single File Component 並不會過 webpack，故 assets 無法正常解析，而 assets 並不是我們在測試中會關心的部分，故使用 stub 替代掉。
  ```vue
  // Foo.vue
  <template>
    <div>
      <img src="~/assets/foo.png" >
    </div>
  </template>
  ```
  ```js
  //__tests__/Foo.spec.js
  import { shallowMount } from '@vue/test-utils'
  import Foo from '../Foo.vue'

  describe('', () => {
    test('', () => {
      const wrapper = shallowMount(Foo) // throw error due to ~/assets/foo.png
    })
  })
  ```
- 相關設定：
  ```js
  // jest.config.js
  module.exports = {
    transform: {
      '\\.(jpg|jpeg|png|gif|eot|otf|webp|svg|ttf|woff|woff2|mp4|webm|wav|mp3|m4a|aac|oga)$':
        'jest-transform-stub'
    }
  }
  ```