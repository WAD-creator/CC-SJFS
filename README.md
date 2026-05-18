# CC-SJFS

# s-SJFS

```java
Uint ram = 512; // vm memory (MB)
long bw = 1000;
int pesNumber = 1; // number of cpus
String vmm = "Xen"; // VMM name


// create VM
Vm vm = new Vm(vmid, brokerId, mips, pesNumber, ram, bw, size, vmm, new CloudletSchedulerSpaceShared());


// add the VM to the vmList
vmlist.add(vm);


// submit vm list to the broker
broker.submitVmList(vmlist);


// Fifth step: Create one Cloudlet
cloudletList = new ArrayList<Cloudlet>();


// Cloudlet properties
int id = 0;
long length = 400000;
long fileSize = 300;
long outputSize = 300;

UtilizationModel utilizationModel = new UtilizationModelFull();

// Cloudlet cloudlet = new Cloudlet(id, length, pesNumber, fileSize, outputSize,utilizationModel, utilizationModel, utilizationModel);
cloudletList.add(new Cloudlet(1,500, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel));
cloudletList.add(new Cloudlet(2,8000, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel));
cloudletList.add(new Cloudlet(3,2, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel));
cloudletList.add(new Cloudlet(4,1000, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel));
cloudletList.add(new Cloudlet(5,4000, pesNumber, fileSize, outputSize, utilizationModel, utilizationModel, utilizationModel));


for (Cloudlet cl : cloudletList) {
    cl.setUserId(brokerId);
    cl.setVmId(vmid);
}
```
# important to check

```text
JARs and class folders on the build path:

Modulepath
└── JRE System Library [jdk-23]

Classpath
└── cloudsim-3.0.3.jar
    └── D:\LP - II\CC\cloudsim-3.0.3\cloudsim-3.0.3\jars
```
