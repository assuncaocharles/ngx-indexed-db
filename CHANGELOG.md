# Changelog

All notable changes to `ngx-indexed-db` are listed here. From 23.2.0 on, entries are generated from
[Conventional Commits](https://www.conventionalcommits.org/) by
[release-please](https://github.com/googleapis/release-please), and each version also has a
[GitHub Release](https://github.com/assuncaocharles/ngx-indexed-db/releases).

## [24.0.0](https://github.com/assuncaocharles/ngx-indexed-db/compare/v23.2.0...v24.0.0) (2026-12-06)


### ⚠ BREAKING CHANGES

* **release:** requires Angular >=16 (the library already relied on assertInInjectionContext). rxjs is now a declared peer dependency. Remove unused Travis CI config; publishing runs on GitHub Actions.

### Features

* [#364](https://github.com/assuncaocharles/ngx-indexed-db/issues/364) - Implement getAllObjectStoreNames ([fa3f10a](https://github.com/assuncaocharles/ngx-indexed-db/commit/fa3f10a3e80f3f803787537defe82e3ac2864b51))
* [#364](https://github.com/assuncaocharles/ngx-indexed-db/issues/364) - Implement getAllObjectStoreNames ([ff571c3](https://github.com/assuncaocharles/ngx-indexed-db/commit/ff571c386513c2af58338e6827325c029da0834d))
* add bulkAdd ([#247](https://github.com/assuncaocharles/ngx-indexed-db/issues/247)) ([503cfe0](https://github.com/assuncaocharles/ngx-indexed-db/commit/503cfe0eb7773d8bfdda0085cdaf7844e9623c74))
* add bulkDelete ([#276](https://github.com/assuncaocharles/ngx-indexed-db/issues/276)) ([ab29d13](https://github.com/assuncaocharles/ngx-indexed-db/commit/ab29d1331deb97036c6778543e046810c267e0b9))
* add feature delete object store ([#277](https://github.com/assuncaocharles/ngx-indexed-db/issues/277)) ([16959db](https://github.com/assuncaocharles/ngx-indexed-db/commit/16959db54c53f458547fffa311873d18672f0c21))
* add functionality for get current database version ([#386](https://github.com/assuncaocharles/ngx-indexed-db/issues/386)) ([b1a091f](https://github.com/assuncaocharles/ngx-indexed-db/commit/b1a091fd80e11a6b2d6cc89bf3a2c1392f67df71))
* added playground ssr ([0a9a4e7](https://github.com/assuncaocharles/ngx-indexed-db/commit/0a9a4e7ddc7cc6c328b1298ef4a6a1890bbb1d47))
* angular supporting v16 ([#367](https://github.com/assuncaocharles/ngx-indexed-db/issues/367)) ([f6b3c51](https://github.com/assuncaocharles/ngx-indexed-db/commit/f6b3c517ffbc7d284051e12a2820a979a7fa14c8))
* apply no-unused-vars rule ([9bf91eb](https://github.com/assuncaocharles/ngx-indexed-db/commit/9bf91ebc8557f5f2959c872a19492e504139cf58))
* apply no-unused-vars rule ([7429b86](https://github.com/assuncaocharles/ngx-indexed-db/commit/7429b866db67b4875f6f0285304829871822bfb9))
* apply prefer-const rule ([f74a0fa](https://github.com/assuncaocharles/ngx-indexed-db/commit/f74a0fa280c188f6132e30203d1bf61d82657f5a))
* bulk get ([#250](https://github.com/assuncaocharles/ngx-indexed-db/issues/250)) ([52a30c5](https://github.com/assuncaocharles/ngx-indexed-db/commit/52a30c5af47dbf779ce446508069c69f13cbd2ad))
* Bulk put method ([#354](https://github.com/assuncaocharles/ngx-indexed-db/issues/354)) ([3314364](https://github.com/assuncaocharles/ngx-indexed-db/commit/3314364ac3586e9753df82a570f01ef37717adfa))
* **eslint:** apply prefer-const rule ([d681f52](https://github.com/assuncaocharles/ngx-indexed-db/commit/d681f524402378eabeb432e7076411aafd262a47))
* handle db versions mismatch ([eec939f](https://github.com/assuncaocharles/ngx-indexed-db/commit/eec939ffff6d1849644afea5dee7d354e6052c84))
* handle db versions mismatch ([#251](https://github.com/assuncaocharles/ngx-indexed-db/issues/251)) ([b37ff36](https://github.com/assuncaocharles/ngx-indexed-db/commit/b37ff36e1cbbb012caecccb6590b5c6387b02444))
* Implement deleteAllByIndex ([5505c60](https://github.com/assuncaocharles/ngx-indexed-db/commit/5505c60102b0341fb8f5d194801a10e975037297))
* Implement deleteAllByIndex ([1376f84](https://github.com/assuncaocharles/ngx-indexed-db/commit/1376f84693032436f9dc15a6cad89f5b3b6ea5c9))
* integrate logics for handling SSR without "forking" logic on service ([11debe1](https://github.com/assuncaocharles/ngx-indexed-db/commit/11debe1db44334abad5d21460371c7bf3bcd49b0))
* integration modern api angular ([1af4fd3](https://github.com/assuncaocharles/ngx-indexed-db/commit/1af4fd3d6ce6aff4b061920765f7542dc580f369))
* **lib:** add find() with prefix, filter and pagination ([320ae2f](https://github.com/assuncaocharles/ngx-indexed-db/commit/320ae2f2322ca5816cad9cc44aed9c7ddf8a223d))
* **lib:** add ready() and make operations wait for database setup ([fd69405](https://github.com/assuncaocharles/ngx-indexed-db/commit/fd694054904e1565d5a01c9bea3c5402f23ba79f)), closes [#134](https://github.com/assuncaocharles/ngx-indexed-db/issues/134)
* **lib:** create indexes declared in storeSchema on existing stores ([965646f](https://github.com/assuncaocharles/ngx-indexed-db/commit/965646f29cb4a8ec954aa2e89a97fdaa99aca2d9)), closes [#369](https://github.com/assuncaocharles/ngx-indexed-db/issues/369)
* replace tslint with eslint ([f040771](https://github.com/assuncaocharles/ngx-indexed-db/commit/f04077116cbf92f13f49933fe212293f6f6159f3))
* replace tslint with eslint ([03b0133](https://github.com/assuncaocharles/ngx-indexed-db/commit/03b01337cf92b0a75617348ea0239df4e19d0000))
* **service:** references [#227](https://github.com/assuncaocharles/ngx-indexed-db/issues/227) and adds additional functionality ([#228](https://github.com/assuncaocharles/ngx-indexed-db/issues/228)) ([a8e84f5](https://github.com/assuncaocharles/ngx-indexed-db/commit/a8e84f5c7d4e5e469b9d709d4baf0833e9fca39e))
* support Angular 22 ([369f0e7](https://github.com/assuncaocharles/ngx-indexed-db/commit/369f0e7aad16ea0e7e3b7d77b7c7a020867d6240))
* **update:** angular 10 and obs ([74c80f6](https://github.com/assuncaocharles/ngx-indexed-db/commit/74c80f6a2993aef21bf7726b8b00ca8cd524eb01))
* **version:** update ([26bf2fe](https://github.com/assuncaocharles/ngx-indexed-db/commit/26bf2fe4e97729fc7314d2650362868b435e365c))


### Bug Fixes

* 209 getAllByIndex not resolved ([#210](https://github.com/assuncaocharles/ngx-indexed-db/issues/210)) ([49f4b29](https://github.com/assuncaocharles/ngx-indexed-db/commit/49f4b294ec6b6b7066694aa7073e255c9b5e8574))
* action ([98cb99e](https://github.com/assuncaocharles/ngx-indexed-db/commit/98cb99e4aa26a954cd615dba109575a082943e53))
* add item and getByKey ([#264](https://github.com/assuncaocharles/ngx-indexed-db/issues/264)) ([e4c6020](https://github.com/assuncaocharles/ngx-indexed-db/commit/e4c6020e3bb275cddf7f1c8073388449b793c01f))
* bulkGet return type ([032b209](https://github.com/assuncaocharles/ngx-indexed-db/commit/032b209bb598ca1c27208d80969b8643e28a73c6))
* bulkGet return type ([25e4f4e](https://github.com/assuncaocharles/ngx-indexed-db/commit/25e4f4eed89709eb92cb89d8456eecaf54af3eca))
* bulkPut typing ([d9e2278](https://github.com/assuncaocharles/ngx-indexed-db/commit/d9e22784cba52f8753ddbfc820ad61a3722beaf7))
* change structure output CSR ([17171b0](https://github.com/assuncaocharles/ngx-indexed-db/commit/17171b05adddadfdfeb91e66f7fdc2b5ad0f1cd9))
* CI build ([#357](https://github.com/assuncaocharles/ngx-indexed-db/issues/357)) ([3a4ccb9](https://github.com/assuncaocharles/ngx-indexed-db/commit/3a4ccb9331972df5d18fa483fc1bad9c1c77a214))
* CodeFactor issues ([bda7533](https://github.com/assuncaocharles/ngx-indexed-db/commit/bda75333269ba70c154a9253e2201e06ef83e5fc))
* count ([09cb662](https://github.com/assuncaocharles/ngx-indexed-db/commit/09cb662ac10cf074f54427684804ba6d46f996e3))
* countByIndex ([2f12d0f](https://github.com/assuncaocharles/ngx-indexed-db/commit/2f12d0f4a70c736ef74fd608ce4b04efbfe5ae40))
* delete ([bc95ab0](https://github.com/assuncaocharles/ngx-indexed-db/commit/bc95ab02a807b21d86170bf178a4c47cceebc20f))
* delete methods ([cc9ef16](https://github.com/assuncaocharles/ngx-indexed-db/commit/cc9ef16e096e5258802ba29f00f3e141c33dde2d))
* dependencies in lock ([6f88678](https://github.com/assuncaocharles/ngx-indexed-db/commit/6f8867815604549e8dac3835f664f9953ac7e81e))
* error code-factor ([fc2646a](https://github.com/assuncaocharles/ngx-indexed-db/commit/fc2646acd76233beb743392f69732dd875ce1e75))
* format ([ae52c11](https://github.com/assuncaocharles/ngx-indexed-db/commit/ae52c112f0fd0929c2ba6ed8dae467ad84596c03))
* format ([72b9dcc](https://github.com/assuncaocharles/ngx-indexed-db/commit/72b9dcc6f52639eda340404db7d359062598e36a))
* getAllByIndex ([76cab8a](https://github.com/assuncaocharles/ngx-indexed-db/commit/76cab8af83403bf769dafab129f01e65e107f97f))
* getAllKeysByIndex ([c2d75d0](https://github.com/assuncaocharles/ngx-indexed-db/commit/c2d75d0e33d131a29e7a149d55af6b0b91d5654c))
* getAllObjectStoreNames ([d629586](https://github.com/assuncaocharles/ngx-indexed-db/commit/d629586278b7e68a60b3fc15c62a0303b62bd3cd))
* getByID observable complete ([#443](https://github.com/assuncaocharles/ngx-indexed-db/issues/443)) ([da477de](https://github.com/assuncaocharles/ngx-indexed-db/commit/da477de16a183b6fcc1bac3cfc93a1f02fa8343e))
* **interface:** move interface ([#216](https://github.com/assuncaocharles/ngx-indexed-db/issues/216)) ([86c2cac](https://github.com/assuncaocharles/ngx-indexed-db/commit/86c2cac06460832371d0a7d652a3c6d4c798b446))
* **lib:** emit write results only after the transaction commits ([c6109b8](https://github.com/assuncaocharles/ngx-indexed-db/commit/c6109b86235ebc57ad850c9ff86e4d582e83e228)), closes [#402](https://github.com/assuncaocharles/ngx-indexed-db/issues/402)
* **lib:** include every key that starts with the find() prefix ([33af281](https://github.com/assuncaocharles/ngx-indexed-db/commit/33af281d5f122455638c3fabeaac649813f0e17f))
* NgxCursorTypes ([c19fadd](https://github.com/assuncaocharles/ngx-indexed-db/commit/c19fadd1011aad0f883579fe3db7b1f226534085))
* observable usages ([#271](https://github.com/assuncaocharles/ngx-indexed-db/issues/271)) ([1b24648](https://github.com/assuncaocharles/ngx-indexed-db/commit/1b24648884cf1e3b058d8d2340c4ddb5cbf3381d))
* openCursor methods ([83d75d5](https://github.com/assuncaocharles/ngx-indexed-db/commit/83d75d53410f5a22bdbf1431ac6f604743474d3a))
* openCursors methods ([1a60cb6](https://github.com/assuncaocharles/ngx-indexed-db/commit/1a60cb63ea8dc279d1074a11518de85806468b57))
* openCursors methods signature ([0a03c5a](https://github.com/assuncaocharles/ngx-indexed-db/commit/0a03c5ad33e579340899708efdc36f5e94f0457c))
* package.json to reduce vulnerabilities ([#229](https://github.com/assuncaocharles/ngx-indexed-db/issues/229)) ([6f1eb64](https://github.com/assuncaocharles/ngx-indexed-db/commit/6f1eb6459eff55e322059a902e5abdea203d60fa))
* passing wrong context this for obs error cathing ([#319](https://github.com/assuncaocharles/ngx-indexed-db/issues/319)) ([d046851](https://github.com/assuncaocharles/ngx-indexed-db/commit/d0468514b1083bb14a19b1132683cf66d8efe80d))
* playground ([2294ee8](https://github.com/assuncaocharles/ngx-indexed-db/commit/2294ee86011de0897ab672fa33ce619a36039ca8))
* playground ([c0c5119](https://github.com/assuncaocharles/ngx-indexed-db/commit/c0c51191170944127680597fcfa96d907f66dbdc))
* playground tests ([b290895](https://github.com/assuncaocharles/ngx-indexed-db/commit/b290895ac65e5a84815e3a670d307fe00e90ad49))
* remove console.log ([#320](https://github.com/assuncaocharles/ngx-indexed-db/issues/320)) ([06cc239](https://github.com/assuncaocharles/ngx-indexed-db/commit/06cc239bb80fefd167d689aa317998849f6ccc6a))
* replace IDBArrayKey with IDBValidKey ([#288](https://github.com/assuncaocharles/ngx-indexed-db/issues/288)) ([81445be](https://github.com/assuncaocharles/ngx-indexed-db/commit/81445bef39048c079e186a37adbc0f8caac7790c))
* **service:** create store dinamically ([#222](https://github.com/assuncaocharles/ngx-indexed-db/issues/222)) ([dcd123a](https://github.com/assuncaocharles/ngx-indexed-db/commit/dcd123ac958e77a96a9053d5beb12e1b86eb2f57))
* **Service:** remove promise return ([12eaffc](https://github.com/assuncaocharles/ngx-indexed-db/commit/12eaffc96fa7233458bb052bfb62ccd6c1f7e6e4))
* **service:** set read mode as parameter  ([#207](https://github.com/assuncaocharles/ngx-indexed-db/issues/207)) ([67208de](https://github.com/assuncaocharles/ngx-indexed-db/commit/67208de911f30592c5cecab02eb7696cbcf9c76d))
* store creation ([#257](https://github.com/assuncaocharles/ngx-indexed-db/issues/257)) ([c96305e](https://github.com/assuncaocharles/ngx-indexed-db/commit/c96305e0f4e191e0b574436218b5140de63d523c))
* **test:** green initial tests ([#215](https://github.com/assuncaocharles/ngx-indexed-db/issues/215)) ([092a566](https://github.com/assuncaocharles/ngx-indexed-db/commit/092a566c926e29326e9bcd567157c3b597d82b4a))
* **types:** allow keypath string array ([#212](https://github.com/assuncaocharles/ngx-indexed-db/issues/212)) ([f8d48eb](https://github.com/assuncaocharles/ngx-indexed-db/commit/f8d48ebae90cb67de951d44f2545701d7bca0408))
* use npm instead yarn ([#414](https://github.com/assuncaocharles/ngx-indexed-db/issues/414)) ([d8feef2](https://github.com/assuncaocharles/ngx-indexed-db/commit/d8feef2af13ea6bd00413bb70ab414a9b20b484e))
* use of any as type declaration ([dc6c1c3](https://github.com/assuncaocharles/ngx-indexed-db/commit/dc6c1c3dd79928d19df056de4565572ad5ea49c5))
* useless observable types ([f07d59c](https://github.com/assuncaocharles/ngx-indexed-db/commit/f07d59c0176b1d7c9432c145a6dd42105a6991be))


### Documentation

* add aparzi as a contributor for code ([#322](https://github.com/assuncaocharles/ngx-indexed-db/issues/322)) ([832f40a](https://github.com/assuncaocharles/ngx-indexed-db/commit/832f40a3e35ed5f30e1b2c488cdf3916e24ba5dd))
* add aparzi as a contributor for maintenance ([#317](https://github.com/assuncaocharles/ngx-indexed-db/issues/317)) ([5a8162a](https://github.com/assuncaocharles/ngx-indexed-db/commit/5a8162aa17307ed705738aee262b3845bbdf94ce))
* add assuncaocharles as a contributor for code, doc, maintenance ([#318](https://github.com/assuncaocharles/ngx-indexed-db/issues/318)) ([b9f31fd](https://github.com/assuncaocharles/ngx-indexed-db/commit/b9f31fd4938ffd884b9bdc7f90f6adc69dcbe945))
* add bulkDelete to the docs ([#279](https://github.com/assuncaocharles/ngx-indexed-db/issues/279)) ([7d77f4c](https://github.com/assuncaocharles/ngx-indexed-db/commit/7d77f4c4f3f453a476cfaeea7b7db31e6cf62799))
* add coolweb as a contributor for maintenance ([#321](https://github.com/assuncaocharles/ngx-indexed-db/issues/321)) ([952f5e4](https://github.com/assuncaocharles/ngx-indexed-db/commit/952f5e4fa180edd589eea0512295b26d9188ddb2))
* add social preview image and Open Graph tags ([9dd2757](https://github.com/assuncaocharles/ngx-indexed-db/commit/9dd2757d3278c2aefb988ac53af5ea86061bb978))
* fix README build badges ([d916864](https://github.com/assuncaocharles/ngx-indexed-db/commit/d916864070fe5c85ad2f257f9131ac954e4dd3f6))
* **lib:** correct misleading JSDoc on service methods ([eb70a42](https://github.com/assuncaocharles/ngx-indexed-db/commit/eb70a42bd597529961ab83b043ade56e92051650))
* point the READMEs to the documentation site ([bc744cd](https://github.com/assuncaocharles/ngx-indexed-db/commit/bc744cdaa9bd6d7ad93a56ac91e06b278e08ad85))
* rebuild the documentation site ([c3b7a45](https://github.com/assuncaocharles/ngx-indexed-db/commit/c3b7a455b79f77a85f81dc584c573b415de5883f))
* update Readme ([#248](https://github.com/assuncaocharles/ngx-indexed-db/issues/248)) ([1a84cc3](https://github.com/assuncaocharles/ngx-indexed-db/commit/1a84cc34cb4fafe609ddefdfe9677ed454a7c919))
* update readme ([#329](https://github.com/assuncaocharles/ngx-indexed-db/issues/329)) ([607a45e](https://github.com/assuncaocharles/ngx-indexed-db/commit/607a45ee39aa78c34a2c6defc6b4355998d2ed35))


### Miscellaneous

* **release:** 23.0.0 ([10dbfb8](https://github.com/assuncaocharles/ngx-indexed-db/commit/10dbfb802166d2b4472c6e0bc78cd753d318db17))

## 23.2.0 (2026-12-06)

### Features

* `find()`: read a store or an index with a single cursor, narrowed by `query` or `prefix`, with an optional `filter` and `offset`/`limit` pagination ([#568](https://github.com/assuncaocharles/ngx-indexed-db/pull/568))

### Bug Fixes

* `find()` with `prefix` includes every key that starts with the prefix ([#572](https://github.com/assuncaocharles/ngx-indexed-db/pull/572))

## 23.1.1 (2026-11-26)

### Documentation

* The READMEs point to the [documentation site](https://assuncaocharles.github.io/ngx-indexed-db/) instead of a hand-written API section ([#567](https://github.com/assuncaocharles/ngx-indexed-db/pull/567))

## 23.1.0 (2026-11-26)

### Features

* `ready(databaseName?)`: a Promise that resolves once the database has been created or upgraded, for example in `provideAppInitializer()` ([#565](https://github.com/assuncaocharles/ngx-indexed-db/pull/565))
* Indexes declared in a store's `storeSchema` are created on existing stores when `version` increases ([#564](https://github.com/assuncaocharles/ngx-indexed-db/pull/564))

### Bug Fixes

* Write methods (`add`, `update`, `bulkAdd`, `bulkPut`, `deleteAllByIndex`) emit only after their transaction commits ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* `bulkAdd` errors instead of hanging when an insert fails ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* `bulkPut([])` completes instead of never emitting ([#562](https://github.com/assuncaocharles/ngx-indexed-db/pull/562))
* A browser database version newer than the config is adopted instead of failing every operation with `VersionError` ([#565](https://github.com/assuncaocharles/ngx-indexed-db/pull/565))

## 23.0.0 (2026-11-26)

### ⚠ BREAKING CHANGES

* Requires Angular 16 or newer, and declares `rxjs` (`^6.5.3 || ^7.4.0`) as a peer dependency ([#555](https://github.com/assuncaocharles/ngx-indexed-db/pull/555))

### Features

* Support Angular 22 ([#555](https://github.com/assuncaocharles/ngx-indexed-db/pull/555))
