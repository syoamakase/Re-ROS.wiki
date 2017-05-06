ROS技術についての記述

## pythonスクリプト上で import *** で使えるようにする

**0.pythonスクリプトを作る**

この例では"src\/dirctory\_name\/test.py"を作ることとする.

**1.rosパッケージのトップにsetup.pyを作成する**

以下のような記述をする.
```
from distutils.core import setup
from catkin_pkg.python_setup import generate_distutils_setup

# fetch values from package.xml
setup_args = generate_distutils_setup(
    packages=['dirctory_name'],
    package_dir={'': 'src'},
)

setup(**setup_args)
```

**2. CmakeList.txt上のcatkin_python_setup()のコメントを外す**

```
## Uncomment this if the package has a setup.py. This macro ensures
## modules and global scripts declared therein get installed
## See http://ros.org/doc/api/catkin/html/user_guide/setup_dot_py.html
catkin_python_setup()
```

**3.ビルド**

これでpython上で以下のような使い方ができる.

`import directory_name.test`