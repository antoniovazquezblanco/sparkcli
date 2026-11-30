test_c_args = []
cc = meson.get_compiler('c')

test_c_args = cc.get_supported_arguments('-D_CRT_SECURE_NO_WARNINGS')
if host_machine.system() != 'windows'
  test_c_args += '-D_POSIX_C_SOURCE=200809L'
endif

# The version script is Python, so this one runs outside the cmocka suite and
# stays available even when cmocka is not.
test(
  'version_script',
  import('python').find_installation(),
  args: [files('version_script_test.py')],
  suite: 'unit',
)

cmocka_dep = dependency('cmocka', required: get_option('tests').enabled())

if not cmocka_dep.found()
  message('cmocka not found: skipping unit tests.')
  subdir_done()
endif

# Tests that reach library internals link those objects directly: the symbols
# are hidden in the shared library, so going through it would not resolve.
internal_test_objects = {
  'color': ['utils/env.c'],
}

unit_tests = [
  'color',
  'hexdump_empty',
  'linkage',
  'log',
  'math',
  'str',
  'strdup',
  'table',
  'table_align',
  'tree',
  'version',
]

# C++ is optional: a C library must not require a C++ compiler to build.
if add_languages('cpp', required: false, native: false)
  test(
    'cxx_headers',
    executable(
      'test_cxx_headers',
      'cxx_headers_test.cpp',
      dependencies: [sparkcli_dep],
      install: false,
    ),
    suite: 'unit',
  )
endif

foreach unit_test : unit_tests
  internal_sources = internal_test_objects.get(unit_test, [])
  test_objects = internal_sources.length() > 0 ? sparkcli_lib.extract_objects(internal_sources) : []

  test(
    unit_test,
    executable(
      'test_' + unit_test,
      'test_' + unit_test + '.c',
      objects: test_objects,
      dependencies: [sparkcli_dep, cmocka_dep],
      c_args: test_c_args,
      install: false,
    ),
    suite: 'unit',
  )
endforeach

# ABI tripwire: the exported symbols must be exactly the SCLI_API declarations.
# ELF only, and only when a shared library was actually built.
nm = find_program('nm', required: false)
if host_machine.system() == 'linux' and get_option('default_library') != 'static' and nm.found()
  sparkcli_shared = get_option('default_library') == 'both' ? sparkcli_lib.get_shared_lib() : sparkcli_lib
  test(
    'abi_exports',
    import('python').find_installation(),
    args: [files('abi_exports.py'), nm.full_path(), sparkcli_shared, sparkcli_public_headers],
    suite: 'unit',
  )
endif
