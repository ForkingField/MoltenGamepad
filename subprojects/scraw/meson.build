project(
  'scraw', 'c',
  version: '0.2.1',
  license: 'ISC',
  license_files: 'LICENSE',
  default_options: ['default_library=static']
)

scr_version = meson.project_version().split('.')

libusb_dep = dependency('libusb-1.0', version: '>=1.0.16', required: true)
threads_dep = dependency('threads')

subdir('scraw')

scraw_sources = files(
  'scraw/context.c',
  'scraw/device.c',
  'scraw/controller.c',
  'scraw/version.c'
)

scraw_lib = library(
  'scraw',
  scraw_sources,
  include_directories: include_directories('scraw'),
  version: meson.project_version(),
  soversion: scr_version[0],
  dependencies: [libusb_dep, threads_dep],
  install: not meson.is_subproject(),
)

if not meson.is_subproject()
  install_headers(
    'scraw/scraw.h',
    ver_h,
    subdir: 'scraw'
  )

  pkgconf = import('pkgconfig')
  pkgconf.generate(
    scraw_lib,
    name: 'scraw',
    description: 'Steam Controller raw access library',
    version: meson.project_version(),
    subdirs: 'scraw',
    libraries: scraw_lib,
    install_dir: join_paths(get_option('libdir'), 'pkgconfig')
  )

  doxygen = find_program('doxygen', required: get_option('build_docs'))
  if doxygen.found()
    doxyfile = configure_file(
      input: 'doc/Doxyfile.in',
      output: 'Doxyfile',
      configuration: {}
    )
    doc_html = custom_target(
      'scraw-doc',
      command: [doxygen, doxyfile],
      input: doxyfile,
      output: 'html',
      build_always_stale: true
    )
    install_subdir(
      join_paths(meson.current_build_dir(), 'doc', 'html'),
      install_dir: join_paths(get_option('datadir'), 'doc', 'scraw')
    )
  else
    message('Doxygen not found. Documentation will not be built.')
  endif

  if get_option('build_scraw_info')
    executable(
      'scraw_info',
      'scraw_info/main.c',
      dependencies: scraw_lib,
      install: true,
      install_dir: get_option('bindir'),
    )
  endif
endif


scraw_dep = declare_dependency(
  link_with: scraw_lib,
  include_directories: [include_directories('.'), include_directories('scraw')],
)

license_dir = get_option('license_dir')

install_data(
  join_paths('LICENSE'),
  install_dir: license_dir,
  rename: 'LICENSE.' + meson.project_name(),
  install_tag: 'licenses',
)
