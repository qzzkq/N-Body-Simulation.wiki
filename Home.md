# **Welcome to the N-Body-Simulation wiki!**

## There are some useful links and sources

### Formulation and specifics of the task:

- https://ru.wikipedia.org/wiki/Гравитационная_задача_N_тел
- https://habr.com/ru/articles/437014/

### Information about OpenGL

- https://learnopengl.com/
- https://habr.com/ru/articles/310790/
- https://habr.com/ru/articles/456932/?ysclid=mg6tdsjvsl487300299
- https://habr.com/ru/users/Megaxela/

### Optimizing the solution

- https://ru.stackoverflow.com/questions/136627/Какие-практичные-методики-оптимизации-кода-opengl-3d-движков-кроме-перечисленных?ysclid=mg6tsoq9eu894240011
- https://www.youtube.com/watch?v=tOlKLJ4WmSE (алгоритм реализации O(nlogn))
- https://en.wikipedia.org/wiki/Barnes–Hut_simulation

### HDF5 format

- https://docs.hdfgroup.org/documentation/hdf5/latest/_getting_started.html - hdf5 format documentation
- https://docs.hdfgroup.org/archive/support/HDF5/doc/cpplus_RM/index.html - hdf5 C++ API documentation

### Algorithm. CUDA
- https://iss.oden.utexas.edu/Publications/Papers/burtscher11.pdf
- https://www.cs.princeton.edu/courses/archive/fall03/cs126/assignments/barnes-hut.html
- https://docs.nvidia.com/cuda/cuda-c-programming-guide/


Имея задачу определить корректность, пользуемся N-Body-Simulation Rebound:
https://github.com/hannorein/rebound
План определения корректности таков: систему (солнечную) запускаем сначала на нашем алгоритме - записываем выходные координаты и скорости тел. после запускаем на rebound - записываем выходные координаты и скорости тел. Далее сравниваем, определяем погрешность.
Алгоритм Rebound имеет научное одобрение (можно зайти на страницу репозитория и посмотреть)

Также для более точных симуляций используем https://ssd.jpl.nasa.gov/horizons/ - API от NASA для получения точных относительных(!) координат космических тел и последующую их выгрузку в симуляцию

Barnes-Hut оригинальный источник
https://www.nature.com/articles/324446a0
Не могу, к сожалению, выставить полную платную версию в репозиторий, но думаю, что кому надо - тот найдет)

Интерполяция Эрмита. 
https://www.cs.cornell.edu/~bindel/class/cs3220-s12/notes/lec19.pdf


RK4 Интегратор
https://en.wikipedia.org/wiki/Runge%E2%80%93Kutta_methods
https://www.encyclopediaofmath.org/index.php?title=Runge-Kutta_method

Yoshida интегратор
https://www.sciencedirect.com/science/article/abs/pii/037596019190907P

WHFast интегратор
https://arxiv.org/abs/1506.01084
