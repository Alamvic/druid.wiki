This repository includes three projects 

- **Core**: General architecture of the compiler. Includes the model of the Intermediate Representation and the implemented Optimizations. Also, it defines some abstract classes to define how to process the input (`IRGenerator`) and generate the output (`CodeGenerator`).

- **Cogit**: Extends the Core to perform _metacompilation_ of JIT compilers for the Pharo VM. [See more here](https://github.com/Alamvic/druid/wiki/Metacompilation-of-JIT-compilers)

- **Opal**: Extends the Core to implement an optimizing bytecode compiler for Pharo. [See more here](https://github.com/Alamvic/druid/wiki/Optimizing-Bytecode-Compiler)


## Metacello Scripts

### Just the Core (without tests) - if you want to EXTEND Druid (eg: make a new compiler)
```st
Metacello new
	repository: 'github://Alamvic/druid:main';
	baseline: 'Druid';
	load: 'Core' 
```

### Cogit - to develop the metacompiler and generate JIT code
```st
Metacello new
	repository: 'github://Alamvic/druid:main';
	baseline: 'Druid';
	load: 'Cogit' 
```

### Opal - to develop the optimizing bytecode compiler
```st
Metacello new
	repository: 'github://Alamvic/druid:main';
	baseline: 'Druid';
	load: 'Opal' 
```
