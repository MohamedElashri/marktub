project('marktub', meson_version: '>=1.3.0', default_options: ['buildtype=release'])

python = import('python').find_installation()
fs = import('fs')
cargo = find_program('cargo')
package_manager = find_program('pnpm')
source = meson.project_source_root()
build = meson.project_build_root()
run_in_repo = [python, '-c', '''
from pathlib import Path
import subprocess
import sys

source, stamp, *command = sys.argv[1:]
subprocess.run(command, cwd=source, check=True)
if stamp:
    Path(stamp).touch()
''', source]

release = get_option('buildtype') in ['release', 'minsize']
native_env = {
  'CARGO_TARGET_DIR': build / 'cargo-target',
}
if host_machine.system() == 'linux' and fs.is_file('/usr/bin/pkg-config')
  native_env += {'PKG_CONFIG': '/usr/bin/pkg-config'}
endif
if not get_option('debug')
  native_env += {'CARGO_INCREMENTAL': '0'}
  native_env += {'CARGO_PROFILE_DEV_DEBUG': 'line-tables-only'}
  native_env += {'CARGO_PROFILE_TEST_DEBUG': 'line-tables-only'}
  native_env += {'CARGO_PROFILE_RELEASE_STRIP': 'symbols'}
endif

# Tauri resolves non-overridden resources and capabilities from src-tauri as usual.
tauri_config = run_command(python, '-c',
  'import json, sys; print(json.dumps({"build": {"frontendDist": sys.argv[1], "beforeBuildCommand": None}}))',
  build / 'frontend', check: true).stdout().strip()
tauri = [package_manager, ['exec', 'tauri']]

run_target('setup', command: [run_in_repo, '', package_manager, ['install', '--frozen-lockfile']])
run_target('dev', command: [run_in_repo, '', tauri, 'dev', '--', '--locked'], env: native_env)

frontend = custom_target('frontend',
  output: 'frontend.stamp',
  command: [run_in_repo, '@OUTPUT@', package_manager, ['run', 'build', '--outDir', build / 'frontend', '--emptyOutDir']],
  build_always_stale: true, env: native_env,
)

desktop = custom_target('desktop',
  output: 'desktop.stamp',
  command: [run_in_repo, '@OUTPUT@', tauri, 'build', '--no-bundle',
            (release ? [] : ['--debug']), '--config', tauri_config, '--', '--locked'],
  depends: frontend, build_always_stale: true, build_by_default: true, console: true, env: native_env,
)

run_target('bundle', command: [run_in_repo, '', tauri, 'build',
                               (release ? [] : ['--debug']), '--config', tauri_config,
                               '--', '--locked'],
  depends: frontend, env: native_env)

test('rust', cargo, args: ['test', '--locked', '--manifest-path', 'src-tauri/Cargo.toml'],
  depends: frontend, workdir: source, env: native_env + {'TAURI_CONFIG': tauri_config},
  suite: 'native', timeout: 900)
test('frontend', package_manager, args: ['test'],
  workdir: source, suite: 'js', timeout: 180)
test('tooling', package_manager, args: ['test:tooling'],
  workdir: source, suite: 'js', timeout: 180)
