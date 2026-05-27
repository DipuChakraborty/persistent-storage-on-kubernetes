kubernetes-persistent-storage-project/
│
├── README.md
├── ARCHITECTURE.txt
├── .gitignore
│
├── manifests/
│   ├── persistent-volume.yaml
│   ├── persistent-volume-claim.yaml
│   ├── nginx-pod.yaml
│   └── nodeport-service.yaml
│
├── troubleshooting/
│   └── storage-node-mismatch.md
│
└── screenshots/
    ├── browser-output.png
    ├── kubectl-get-pods.png
    ├── kubectl-get-pv-pvc.png
    ├── kubectl-get-services.png
    └── pod-mounted-storage.png
