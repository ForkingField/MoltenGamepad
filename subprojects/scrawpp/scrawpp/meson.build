ver_hpp = configure_file(
  input: 'version.hpp.in',
  output: 'version.hpp',
  configuration: {
    'SCRAWPP_VERSION_MAJOR': scrpp_version[0],
    'SCRAWPP_VERSION_MINOR': scrpp_version[1],
    'SCRAWPP_VERSION_PATCH': scrpp_version[2],
    'SCRAWPP_VERSION': meson.project_version()
  },
)
