Passed to ATS as `--cluster-crds` (see `.ats/main.yaml`). It replaces the CRDs ATS bootstraps by
default, which include `policymanifests.policy.giantswarm.io`; this chart installs that CRD itself,
and Helm refuses to install over a CRD it does not own. The chart needs no other CRDs, so the
directory holds only the existing `default` Namespace, as `kubectl apply` rejects an empty one.
