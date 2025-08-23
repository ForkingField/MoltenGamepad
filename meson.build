project(
  'moltengamepad', 'cpp',
  version: files('version.txt'),
  license: 'MIT',
  license_files: 'LICENSE',
  default_options: ['cpp_std=c++14'],
)

cc = meson.get_compiler('cpp')

## depends
udev_dep    = dependency('libudev', required: true)
threads_dep = dependency('threads')  # portable -pthread
dl_dep      = cc.find_library('dl', required: true)  # fallback for libdl

license_dir = get_option('license_dir')

udev_dir = join_paths(
  dependency('udev', required: true).get_pkgconfig_variable('udevdir'),
  'rules.d'
)

systemd_unit_dir = dependency('systemd', required: true).get_pkgconfig_variable('systemdsystemunitdir')

## include
subdir('source')
subdir('config')
subdir('moltengamepadctl')

## prepare
generate_eventlists = custom_target(
  'generate_eventlists',
  input: 'tools/generate_key_codes',
  output: ['key_list.cpp', 'axis_list.cpp', 'rel_list.cpp'],
  command: ['sh', '@INPUT@'],
  build_by_default: true,
)

mg_core = static_library(
  'mg_core',
  sources: core_srcs + generate_eventlists,
  dependencies: [udev_dep, threads_dep, dl_dep],
  include_directories: ['source/core/eventlists'],
  install: false,
)

final_builtin_plugins = []
final_modular_plugins = []
unknown_plugins = []

builtin_plugins = get_option('builtin_plugins')
modular_plugins = get_option('modular_plugins')

foreach p: builtin_plugins + modular_plugins
  x = p.to_lower()
  if not known_plugins.contains(x)
    unknown_plugins += [x]
  elif builtin_plugins.contains(x)
    final_builtin_plugins += [x]
  elif not final_builtin_plugins.contains(x)
    final_modular_plugins += [x]
  endif
endforeach

message('\n[Plugin Summary]')
message('Static plugins: ' + ', '.join(final_builtin_plugins))
message('Modular plugins: ' + ', '.join(final_modular_plugins))
if unknown_plugins.length() > 0
  message('Unknown plugins: ' + ', '.join(unknown_plugins))
endif

linked_plugins = []
foreach name: final_builtin_plugins
  deps = []
  foreach dep: plugin_deps[name]
    new_dep = dependency(dep, required: false)
    if not new_dep.found()
      new_subproj = subproject(dep, default_options: ['license_dir=' + license_dir])
      new_dep = new_subproj.get_variable(dep + '_dep')
    endif
    deps += new_dep
  endforeach

  linked_plugins += static_library(
    name,
    plugin_sources.get(name, []),
    dependencies: deps,
    install: false,
  )
endforeach

foreach name: final_modular_plugins
  linked_plugins += shared_library(
    name,
    plugin_sources.get(name, []),
    dependencies: plugin_deps.get(name, []),
    install: false,
  )
endforeach

## executable and data
executable(
  'moltengamepad',
  [],  # no direct sources, just link libs
  link_with: [mg_core] + linked_plugins,
  install: true,
  install_tag: 'bin',
)

service_file = configure_file(
  input: 'installation/systemuser/systemd.service.in',
  output: 'moltengamepad.service',
  configuration: {
    'prefix': get_option('prefix'),
    'bindir': get_option('bindir'),
  }
)

install_data(
  service_file,
  install_dir: systemd_unit_dir,
  install_tag: 'sysuser',
)

sysusers_dir = join_paths(get_option('libdir'), 'sysusers.d')
install_data('installation/systemuser/sysusers.conf',
  rename: 'moltengamepad.conf',
  install_dir: sysusers_dir,
  install_tag: 'sysuser',
)

tmpfiles_dir = join_paths(get_option('libdir'), 'tmpfiles.d')
install_data('installation/systemuser/tmpfiles.conf',
  rename: 'moltengamepad.conf',
  install_dir: tmpfiles_dir,
  install_tag: 'sysuser',
)

install_data('installation/systemuser/udev.rules',
  install_dir: udev_dir,
  rename: '72-moltengamepad.rules',
  install_tag: 'sysuser',
)

install_data('installation/systemuser/udev-seat.rules',
  install_dir: udev_dir,
  rename: '70-moltengamepad-seat.rules',
  install_tag: 'seat',
)

install_data(
  join_paths('LICENSE'),
  install_dir: license_dir,
  rename: 'LICENSE.' + meson.project_name(),
  install_tag: 'licenses',
)

manpage_opt = get_option('manpage')
if not manpage_opt.disabled()
  go_md2man = find_program('go-md2man', required: manpage_opt.enabled())

  if go_md2man.found()
    man_md = files(
      'documentation/manpage-start.md',
      'README.md',
      'documentation/config_files.md',
      'documentation/profiles.md',
      'documentation/gendev.md',
      'documentation/manpage-end.md',
    )

    concat_md = custom_target(
      'concat_md',
      output: 'moltengamepad.1.md',
      input: man_md,
      command: ['cat', '@INPUT@'],
      capture: true,
    )

    manpage = custom_target(
      'manpage',
      output: 'moltengamepad.1',
      input: concat_md,
      command: ['go-md2man', '-in=@INPUT@', '-out=@OUTPUT@'],
      build_by_default: true,
      install: true,
      install_dir: join_paths(get_option('mandir'), 'man1'),
      install_tag: 'man',
    )
  endif
endif
