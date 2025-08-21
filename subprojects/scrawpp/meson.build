project(
  'scrawpp',
  'cpp',
  version: '0.2.1',
  default_options: ['default_library=static']
)

scrpp_version = meson.project_version().split('.')

scraw_dep = dependency(
    'scraw',
    version  : '>=' + meson.project_version(),
    fallback : ['scraw', 'scraw_dep'],
    required : true
)

subdir('scrawpp')

scrawpp_dep = declare_dependency(
  include_directories: [include_directories('.'), include_directories('scrawpp')],
  sources: ver_hpp,
  dependencies: scraw_dep
)

if not meson.is_subproject()
  install_headers(
    'scrawpp/context.hpp',
    'scrawpp/controller.hpp',
    'scrawpp/errors.hpp',
    ver_hpp,
    subdir: 'scrawpp'
  )

  pkgconf = import('pkgconfig')
  pkgconf.generate(
    name: 'scrawpp',
    description: 'C++ wrapper for scraw',
    version: meson.project_version(),
    subdirs: 'scrawpp',
    requires: 'scraw',
    install_dir: join_paths(get_option('libdir'), 'pkgconfig')
  )
endif
