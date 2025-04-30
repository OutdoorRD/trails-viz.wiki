Front end and back end must be built separately. Run the following commands form the root of the project - `trails-viz`

## App Build (Front End)
```shell script
$ cd trails-viz-app
$ npm run build
$ cd ..
```
This will create a `dist` folder in `trails-viz-app` with all the static html contents

## API Build (Back End)

```shell script
$ cd trails-viz-api
$ python setup.py bdist_wheel
$ cd ..
```

This will create a `trailsvizapi-x.x.x-py3-none-any.whl` file in `trails-viz-api/dist` folder.