See also https://github.com/solokeys/solo or https://docs.solokeys.io/solo/repo-readme/

build the simulator

    mkdir -p fido2/solo
    cd fido2/solo
    git clone --recurse-submodules https://github.com/solokeys/solo
    make all

run the simulator
    
```
$ ./main
[DEBUG] Using UDP backing
state file exists
[STOR] Auth state is initialized
[STOR] pin code: "1234567890"
[STOR] attempts_left: 5
```

test using the simulator

    pip3 install virtualenv
    virtualenv venv
    . venv/bin/activate
    pip install -r tools/requirements.txt
    python tools/testing/main.py sim u2f

Note that several files are generated in simulator mode (`resident_keys.bin` `authenticator_state.bin`, `authenticator_state2.bin`).


    