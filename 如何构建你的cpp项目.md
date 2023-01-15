## 问题
当克隆完成后，应该如何添加c++文件、编译并运行呢？

## 方案

此项目并不依赖于visual studio，因此，用任何的文本编辑器、IDE都是可以的（不过暂且只支持生成visual studio的项目）。
关于如何编写cmake，请参考第一篇wiki[如何理解这个项目](https://github.com/black-pwq/g5-project/wiki/%E5%A6%82%E4%BD%95%E7%90%86%E8%A7%A3%E8%BF%99%E4%B8%AA%E9%A1%B9%E7%9B%AE)

- Q: 新的源文件添加在哪

  - A: /src下。在src下你可以添加任何源文件并以你喜欢的方式组织目录。再次强调，这并不影响在visual studio中项目的结构。

- Q: 源文件要引用其他源文件怎么办

  - A: 首先需要创建你的源文件，其次还需要在*同目录*下创建CMakeLists.txt文件（文件名不可变）。在CMakeLists中指定你需要的头文件及其目录等。

- Q: 既然/src下的结构无法影响visual studio中项目的结构，我该如何调整vs中的项目结构

  - A: 对生成的target调整文件夹属性，例如：
```cmake
set_target_properties(your_project_name PROPERTIES FOLDER in_which_folder_you_want_to_place)
// e.g. place target main in folder main
// set_target_properties(main PROPERTIES FOLDER "main")
```
将会进入`./src/in_which_folder_your_project_locate`目录下寻找那个目录下的CMakeLists.txt文件并执行编译等操作。
`set_target_properties(your_project_name PROPERTIES FOLDER in_which_folder_you_want_to_place)`将会把你的项目放置在你规定的文件夹下，此时的文件夹才会显示在visual studio中的项目中。

- Q: 如何编译我的项目

  - A: 确保你在根目录下，执行`.\cmake_vs.ps1`，请仔细观察是否有错误


- Q: 如何运行我的项目

  - A: 运行`.\cmake_vs.ps1`后，所有的可执行文件都会放在/build/bin/Debug/下，你可以使用`./build/bin/Debug/your_project_dir/your_project_name`执行。Debug中的相对目录与src中的相对目录是一致的。（因此不需要打开visual studio）


