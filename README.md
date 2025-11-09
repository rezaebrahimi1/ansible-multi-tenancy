# Description
This Project is designed to automate the process of resources generation needed for providing a multi-tenancy environment. following resources can be deployed using this project:
- roles: multitenancy

  1- Create namespace in determined clusters

  2- Apply label to nodes and node-selector annotation to namespaces for scheduling where pods on that namespaces should be deployed

  3- Apply pod-admission-controler on namespaces

  4- Apply resource-quota on namespaces

  5- Apply limit range on namespaces

  6- Apply network policy on namepsaces 

  7- Create users on different clusters

  8- Create RBAC rules for different users on specified namespaces  

  9- Provide a comprehensive view of all roles assigned to users in the cluster.

## Getting started
To get start with the project do following steps:

---

> git clone https://github.com/rezaebrahimi1/ansible-multi-tenancy.git


> sudo apt install python3.10-venv python3-pip -y

> pip3 install kubernetes pyyaml jsonpatch==1.33

> python3 -m venv venv

> source venv/bin/activate

> pip install ansible==9.1.0

---

## Usage
- roles: multitenancy

  1- To create all resources: (define users and namespace_specs lists)
  > ansible-playbook playbook.yml -i inventory

  2- To create namespaces: (just define namespace_specs lists, users list can be empty)
  > ansible-playbook playbook.yml -i inventory -t create_namespace

  3- To create label for nodes: (just define namespace_specs lists, users list can be empty)
  > ansible-playbook playbook.yml -i inventory -t label_node

  4- To create label and annotations for namespaces: (just define namespace_specs lists, users list can be empty)
  ansible-playbook playbook.yml -i inventory -t label_annotate_ns

  5- To create resource quota on namespaces: (just define namespace_specs lists, users list can be empty)
  > ansible-playbook playbook.yml -i inventory -t resource_quota

  6- To create limit range on namespaces: (just define namespace_specs lists, users list can be empty)
  > ansible-playbook playbook.yml -i inventory -t limit_ranges

  7- To create neetwork policy on namespaces: (just define namespace_specs lists, users list can be empty)
  > ansible-playbook playbook.yml -i inventory -t network_policy

  8- To create users on clusters: (just define users lists, namespace_specs list can be empty)
  > ansible-playbook playbook.yml -i inventory -t create_users

  9- To create RBAC on namespaces: (just define users lists, namespace_specs list can be empty)
  > ansible-playbook playbook.yml -i inventory -t rbac

## Notes
  - When you defined a cluster in clusters_config object, the ansible role will delete all k8s user roles that are not defined for that cluster (in users object).
 - When you defined a cluster in clusters_config object, if that cluster is not defined on namespace_spec objects, the ansible role do not change namespace configurations for that namespace on that cluster. 
 - When you don't determined the values that are existed in resource_quota, limit_range or pod_admission_control objects, the default value defined in defaults/main.yaml will be replaced by them.
 - The variables defined in vars/main.yml are your source of truth, so:
   - All node labels will be deleted if it is not determined in you variables.
   - Your namespace annotation and labels is exactly the same as what you defined. so every user-defined annotation and labels on namespaces will be replaced.
   - Every change to pod_admission_control, limit_range and resource quota will be applied as you defined.

## Vars for regular use cases
---
# vars file for multi-tenancy
```
clusters_config:
  public: /home/ansible/k8s-namespace-resources/clusters/cluster1.yaml
  local: /home/ansible/k8s-namespace-resources/clusters/cluster2.yaml

expiration_date: 77760000
# Users
users:
  - name: "alex"
    clusters:
      - public
      - local
    rbac: 
      - namespace: ns3
        rules:
          - apiGroups:  # 1st API group
              - '*'      # An empty string designates the core API group.
            resources:
              - deployments
              - services
              - ingresses
              - horizontalpodautoscalers
              - events
              - pods
              - pods/log
              - configmaps
              - secrets
              - serviceaccounts
              - replicasets
            verbs:
              - '*'
   
# namespace_specs
namespace_specs:
  - namespace: ns3
    clusters:
      - name: public
        nodes:
          - nod4
      - name: local
        nodes: 
          - nod4
    pod_admission_control:
      enforce: restricted
    resource_quota: 
    # Compute
      cpu:
        limits: "500m"
        requests: "100m"
      memory:
        limits: "1G"
        requests: "1Mi"
    # Storage
      storage:
        requests: "0"
        ephemeral:
          requests: "0"
          limits: "0"
    # Object Count
      count:
        configmaps: "0"
        pvcs: "0"
        pods: "100"
        replicationcontrollers: "100"
        resourcequotas: "1"
        services:
          service: 25
          loadbalancers: 0
          nodeports: 0
        secrets: "25"
        cronjobs: "0"
        jobs: "0"
        statefulsets: "0"
        replicasets: "100"
        deployments: "25"

    limit_range:
      cpu:
        default:
          limit: "500m"
          request: "200m"
        max: "4Gi"
        min: "100m"
      memory:
        default:
          limit: "1G"
          request: "256m"
        max: "4G"
        min: "128m"
    network_policy:
      policy_types:
        - Ingress
        - Egress
      from: 
        - from:
          - ipBlock:
              cidr: 172.17.0.0/16
              except:
              - 172.17.2.0/24
          - namespaceSelector:
              matchLabels:
                project2: myproject2
          ports:
          - port: 6379
            protocol: TCP
          - port: 6378
            protocol: TCP
      to:
        - to:
          - ipBlock:
              cidr: 10.0.0.0/24
          ports:
            - protocol: TCP
              port: 5978
```
