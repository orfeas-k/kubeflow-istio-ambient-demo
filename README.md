# Migrating Kubeflow to Istio Ambient

Kubeflow gives each profile a separate namespace for user workloads. Tenants share services such as Kubeflow Pipelines (KFP). A pipeline step needs to reach the shared API without gaining access to another tenant's experiments. The notebook controller needs to query kernels across profiles without unrestricted access to notebooks.

These prototypes explore how to preserve those boundaries when migrating Kubeflow from Istio sidecars to ambient mode. The migration splits workload identity checks and HTTP authorization across different proxies.

## Use cases

Use case C tests access to experiments, models and services in two profiles. The last three rows describe additional permissions defined by the policies.

| Guide | Scenario | Expected behaviour |
| --- | --- | --- |
| [A. Web access](./use-case-a-web-application-access/) | A user signs in and opens the Jupyter web app. | They can view their notebooks and request a new one. |
| [B. Pipeline execution](./use-case-b-kfp-from-user-pods-access/) | A user starts the **Data passing** pipeline. | The pipeline steps can reach shared KFP services and the run completes. |
| [C. Experiments](./use-case-c-programmatic-access-using-k8s-token/) | A user lists experiments from outside the cluster with a Kubernetes service account token. | They can list experiments in their own profile. The same request for the other profile is denied. |
| [C. Model predictions](./use-case-c-programmatic-access-using-k8s-token/#results) | A user requests predictions from a KServe model in each profile. | Their own model returns predictions. Access to the other user's model is denied. |
| [C. Workload access](./use-case-c-programmatic-access-using-k8s-token/#results) | A user connects to the KFP artifact UI from a notebook. | Workloads in the same profile can communicate. The other profile denies the notebook access to its artifact UI. |
| [C. Access through the UI](./use-case-c-programmatic-access-using-k8s-token/#user-authorizationpolicy-resources) | A user opens a workload in their profile. | The ingress gateway and KFP UI can forward requests on behalf of the profile owner. |
| [C. Notebook management](./use-case-c-programmatic-access-using-k8s-token/ns-owner-access-istio-ap-l7-waypoint.yaml) | The notebook controller checks which kernels are running. | It can query kernels across profiles without unrestricted access to notebooks. |
| [C. Monitoring](./use-case-c-programmatic-access-using-k8s-token/ns-owner-access-istio-ap-l7-waypoint.yaml) | A monitoring tool checks a workload's health or collects metrics. | Any caller reaching the waypoint can access the health, metrics and drain endpoints. |

## Where authorization happens

In sidecar mode, the destination proxy could check both the calling workload and the HTTP request. In ambient mode, **ztunnel**, a proxy on each node, checks workload identity at L4. It cannot evaluate HTTP headers, methods or paths. [Use case C](./use-case-c-programmatic-access-using-k8s-token/#namespace-wide-l7-authorization) shows ztunnel omitting those rules from the original profile policy.

A **waypoint** is an optional proxy that checks the caller and HTTP request at L7. When it forwards a request, the destination ztunnel sees the waypoint as the caller.

Two policies implement [default deny](https://istio.io/latest/docs/ops/best-practices/security/#default-deny-pattern-with-waypoints), [one for mesh workloads](./use-case-a-web-application-access/global-allow-nothing.yaml) and [one for waypoints](./use-case-a-web-application-access/waypointclass-allow-nothing-ap.yaml). Explicit L4 rules then allow each waypoint to reach its destination workloads.

The diagram shows selected request paths after all three stages, omitting ztunnel hops.

```mermaid
flowchart TD
    G["Ingress gateway"] -->|/jupyter/| J["Jupyter web app"]
    G -->|/pipeline| U["Pipelines UI"]
    G -->|Prediction| P["Profile waypoint"]
    P --> I["KServe predictor"]
    U --> W["Kubeflow waypoint"]
    S["Pipeline step"] --> W
    W --> K["Pipelines API"]
```

### Shared services

Gateway API `HTTPRoute` resources attach to one ingress gateway. Browser login uses oauth2-proxy and Dex. The gateway validates the JWT, forwards the token and copies the [Dex email](./use-case-a-web-application-access/ingress-gateway-ra-dex-jwt.yaml) or [Kubernetes token subject](./use-case-c-programmatic-access-using-k8s-token/ingress-gateway-ra-m2m-token-issuer.yaml) into `kubeflow-userid`. Jupyter relies on this header, so its [L4 policy](./use-case-a-web-application-access/jwa-ap-l4-ingressgateway.yaml) admits only the gateway.

Use case A creates `kubeflow-waypoint` without enrolling any Services. Use case B enrolls only `ml-pipeline` and `ml-pipeline-ui`, avoiding an extra hop for other Services in `kubeflow`. Ingress reaches the Pipelines UI directly under a [separate L4 rule](./use-case-b-kfp-from-user-pods-access/kfp-ap-l4.yaml).

The [KFP waypoint policies](./use-case-b-kfp-from-user-pods-access/kfp-ap-l7.yaml) let trusted service accounts such as `ml-pipeline-ui` forward `kubeflow-userid` to the API. A pipeline step in a user namespace cannot supply that header. It authenticates with its mounted service account token, either directly or through the KFP UI. On the UI path, the waypoint also requires the `Authorization` header. The API validates the token through Kubernetes `TokenReview` and checks permissions in the requested namespace.

### User namespaces

Kubeflow creates Services as users deploy notebooks and models. Use case C assigns one waypoint per profile and [routes ingress through it](https://istio.io/latest/docs/ambient/usage/waypoint/#ingress-gateways-and-waypoints) with `istio.io/ingress-use-waypoint=true`. Attaching the [owner policy](./use-case-c-programmatic-access-using-k8s-token/ns-owner-access-istio-ap-l7-waypoint.yaml) to that waypoint covers new Services without creating a policy for each one.

The control plane and profile waypoints handle Service traffic only. Direct pod IP traffic remains subject to L4 checks. The [namespace L4 policy](./use-case-c-programmatic-access-using-k8s-token/ns-ap-l4-waypoint.yaml) admits the local waypoint's identity, so calling a pod directly does not grant the caller the same access.

Some shared components need access to a specific Service in each profile. For example, a [Service policy](./use-case-c-programmatic-access-using-k8s-token/ml-pipeline-visualization-ap-l7-ml-pipeline.yaml) lets the KFP API call the visualization server without granting it access to every Service in the namespace.

## Running the prototypes

> [!WARNING]
> Use a disposable cluster. Clean setup deletes all Istio authorization policies and Istio gateways in `kubeflow`, `istio-system` and `knative-serving`, all network policies in `kubeflow` and all request authentication resources in `istio-system`. Use case C replaces a cluster role binding and scales the Pipelines profile controller to zero.

Start with a working Kubernetes cluster, `kubectl`, `kustomize`, `curl` and permissions to manage cluster resources. Follow the guides in order, from their respective directories. The proposed design would automate profile waypoints, policies and notebook routes. The prototypes configure them manually.

1. [Clean setup](./clean-setup/). Install the Gateway API CRDs and use the guide's custom Kubeflow branch for the ambient deployment.
2. [A. Web access](./use-case-a-web-application-access/). Verify login through the ingress port forward. Skip the [alternative waypoint setup](./use-case-a-web-application-access/waypoint/) for this sequence.
3. [B. Pipelines](./use-case-b-kfp-from-user-pods-access/). Use the deployed ConfigMap and pod names when disabling sidecar injection. Run **Data passing**.
4. [C. Programmatic access](./use-case-c-programmatic-access-using-k8s-token/). For cross-profile tests, create the second profile before changing controller permissions. Verify ingress waypoint routing and check the token issuer and JWKS proxy against the cluster configuration.
