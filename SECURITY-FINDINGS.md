# Security findings — Secanner

Scanned 2026-12-27T00:12:05Z by the secstack pipeline (Trivy · TruffleHog · Semgrep · ZAP).

| | |
|---|---|
| Findings | 925 (634 open, 291 accepted, 0 closed) |
| Risk bands | critical: 635, high: 5, info: 260, low: 5, medium: 20 |
| Severity | CRITICAL: 31, HIGH: 630, LOW: 256, UNKNOWN: 8 |
| Known exploited (CISA KEV) | 0 |
| Past SLA | 0 |
| Fixes in this pull request | 1 |

## Top risks

Ranked by the risk engine (CVSS × EPSS × reachability × asset criticality; KEV overrides the ceiling).

| Risk | Severity | Finding | Where | Reachability | EPSS | KEV | SLA |
|---|---|---|---|---|---|---|---|
| 100 (critical) | CRITICAL | GitHub Personal Access Token (`github-pat`) | unittests/scans/github_secrets_detection_report/github_secrets_detection_report_many_vul.json:300 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/kingfisher/many_findings.json:57 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/kingfisher/one_finding.json:15 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:1 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:2 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:3 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:7 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | GitHub Fine-grained personal access tokens (`github-fine-grained-pat`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:15 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | GitHub Personal Access Token (`github-pat`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:14 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | GitLab Personal Access Token (`gitlab-pat`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:16 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | HIGH | Asymmetric Private Key (`private-key`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:23 | reachable | n/a |  | 2027-01-26 |
| 100 (critical) | HIGH | Asymmetric Private Key (`private-key`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:24 | reachable | n/a |  | 2027-01-26 |
| 100 (critical) | HIGH | Asymmetric Private Key (`private-key`) | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:25 | reachable | n/a |  | 2027-01-26 |
| 100 (critical) | CRITICAL | AWS Access Key ID (`aws-access-key-id`) | unittests/scans/rusty_hog/gottingenhog_many_vulns.json:31 | reachable | n/a |  | 2027-01-03 |
| 100 (critical) | CRITICAL | Stripe Secret Key (`stripe-secret-token`) | unittests/scans/rusty_hog/gottingenhog_many_vulns.json:67 | reachable | n/a |  | 2027-01-03 |

## Root-cause clusters

One fix closes every finding in a cluster.

| Cluster | Findings | Fix |
|---|---|---|
| `secret:github-pat` | 8 | GitHub Personal Access Token |
| `secret:aws-access-key-id` | 18 | AWS Access Key ID |
| `secret:private-key` | 3 | Asymmetric Private Key |
| `secret:Postgres` | 31 | Postgres credential |
| `secret:Gitlab` | 17 | Gitlab credential |
| `secret:PrivateKey` | 11 | PrivateKey credential |
| `secret:Wit` | 55 | Wit credential |
| `secret:Box` | 2 | Box credential |
| `secret:NpmToken` | 14 | NpmToken credential |
| `secret:JDBC` | 103 | JDBC credential |

## Vulnerabilities (SCA, Trivy)

| Severity | Risk | Advisory | Package | Installed | Fixed | File | KEV | EPSS | Triage |
|---|---|---|---|---|---|---|---|---|---|
| HIGH | 26.5 | CVE-2026-133245 | parse5 | 7.3.0 | 8.1.1 | components/yarn.lock |  | 0.006 | open |

## Container base images (Trivy image)

| Severity | Risk | Advisory | Package | Installed | Fixed | File | KEV | EPSS | Triage |
|---|---|---|---|---|---|---|---|---|---|
| HIGH | 63.2 | CVE-2026-86144 | libxml2 | 2.13.9-r2 | 2.13.9-r3 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 63.1 | CVE-2026-11979 | libxml2 | 2.13.9-r2 | 2.13.9-r5 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.001 | open |
| HIGH | 63.1 | CVE-2026-86138 | libxml2 | 2.13.9-r2 | 2.13.9-r4 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.001 | open |
| HIGH | 63.1 | CVE-2026-86139 | libxml2 | 2.13.9-r2 | 2.13.9-r4 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.001 | open |
| HIGH | 63.1 | CVE-2026-86140 | libxml2 | 2.13.9-r2 | 2.13.9-r4 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 63.1 | CVE-2026-86142 | libxml2 | 2.13.9-r2 | 2.13.9-r4 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 61.2 | CVE-2026-140044 | busybox | 1.37.0-r31 | 1.37.0-r32 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.007 | open |
| HIGH | 61.2 | CVE-2026-140044 | busybox-binsh | 1.37.0-r31 | 1.37.0-r32 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.007 | open |
| HIGH | 61.2 | CVE-2026-140044 | ssl_client | 1.37.0-r31 | 1.37.0-r32 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.007 | open |
| HIGH | 61 | CVE-2026-107494 | libcrypto3 | 3.5.9-r0 | 3.5.10-r0 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.005 | open |
| HIGH | 61 | CVE-2026-124709 | libcrypto3 | 3.5.9-r0 | 3.5.9-r2 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.005 | open |
| HIGH | 61 | CVE-2026-107494 | libssl3 | 3.5.9-r0 | 3.5.10-r0 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.005 | open |
| HIGH | 61 | CVE-2026-124709 | libssl3 | 3.5.9-r0 | 3.5.9-r2 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.005 | open |
| HIGH | 60.9 | CVE-2026-124747 | busybox | 1.37.0-r31 | 1.37.0-r35 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.004 | open |
| HIGH | 60.9 | CVE-2026-124747 | busybox-binsh | 1.37.0-r31 | 1.37.0-r35 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.004 | open |
| HIGH | 60.9 | CVE-2026-124747 | ssl_client | 1.37.0-r31 | 1.37.0-r35 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.004 | open |
| HIGH | 60.8 | CVE-2026-38754 | busybox | 1.37.0-r31 | 1.37.0-r33 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 60.8 | CVE-2026-38754 | busybox-binsh | 1.37.0-r31 | 1.37.0-r33 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 60.8 | CVE-2026-38754 | ssl_client | 1.37.0-r31 | 1.37.0-r33 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |
| HIGH | 59.1 | CVE-2026-86143 | libxml2 | 2.13.9-r2 | 2.13.9-r4 | nginx:1.31.9-alpine@sha256:0713660ff64e819a478be0d69ae314e52d21623c93672edd9f381a6e66fd95ff (alpine 3.24.4) |  | 0.002 | open |

## Secrets (TruffleHog + Trivy)

| Severity | Risk | Rule | File:Line | Detail | Triage |
|---|---|---|---|---|---|
| CRITICAL | 100 | github-pat | unittests/scans/github_secrets_detection_report/github_secrets_detection_report_many_vul.json:300 | GitHub Personal Access Token | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/kingfisher/many_findings.json:57 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/kingfisher/one_finding.json:15 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:1 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:2 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:3 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:7 | AWS Access Key ID | open |
| CRITICAL | 100 | github-fine-grained-pat | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:15 | GitHub Fine-grained personal access tokens | open |
| CRITICAL | 100 | github-pat | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:14 | GitHub Personal Access Token | open |
| CRITICAL | 100 | gitlab-pat | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:16 | GitLab Personal Access Token | open |
| HIGH | 100 | private-key | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:23 | Asymmetric Private Key | open |
| HIGH | 100 | private-key | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:24 | Asymmetric Private Key | open |
| HIGH | 100 | private-key | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:25 | Asymmetric Private Key | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/rusty_hog/gottingenhog_many_vulns.json:31 | AWS Access Key ID | open |
| CRITICAL | 100 | stripe-secret-token | unittests/scans/rusty_hog/gottingenhog_many_vulns.json:67 | Stripe Secret Key | open |
| CRITICAL | 100 | github-pat | unittests/scans/secretlint/secretlint_many_vuln.json:43 | GitHub Personal Access Token | open |
| CRITICAL | 100 | github-pat | unittests/scans/secretlint/secretlint_many_vuln.json:77 | GitHub Personal Access Token | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/talisman/many_findings.json:17 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/talisman/many_findings.json:23 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/talisman/many_findings.json:29 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/talisman/many_findings.json:44 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/talisman/many_findings.json:61 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_git.json:1 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_git_repeated_commits.json:1 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_git_repeated_commits.json:2 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_git_repeated_commits.json:3 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_git_repeated_commits.json:4 | AWS Access Key ID | open |
| CRITICAL | 100 | aws-access-key-id | unittests/scans/trufflehog/v3_github.json:1 | AWS Access Key ID | open |
| CRITICAL | 100 | github-pat | unittests/scans/two_ms/many_findings.json:55 | GitHub Personal Access Token | open |
| CRITICAL | 100 | github-pat | unittests/scans/two_ms/many_findings.json:96 | GitHub Personal Access Token | open |
| CRITICAL | 100 | github-pat | unittests/scans/two_ms/many_findings.json:99 | GitHub Personal Access Token | open |
| CRITICAL | 100 | github-pat | unittests/scans/two_ms/many_findings.json:137 | GitHub Personal Access Token | open |
| HIGH | 100 | Postgres | docker-compose.override.integration_tests.yml:59 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.override.integration_tests.yml:36 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.override.integration_tests.yml:43 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.override.integration_tests.yml:47 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.yml:122 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.yml:61 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.yml:83 | Postgres credential | open |
| HIGH | 100 | Postgres | docker-compose.yml:104 | Postgres credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.de.md:24 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.es.md:24 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.it.md:24 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.fr.md:24 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.pt-br.md:24 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.md:23 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.ja.md:23 | Gitlab credential | open |
| HIGH | 100 | Gitlab | docs/content/asset_modelling/OS_hierarchy/OS__source-code-repositories.zh-hans.md:23 | Gitlab credential | open |
| HIGH | 100 | Postgres | scripts/build_schema_snapshot.sh:89 | Postgres credential | open |
| HIGH | 100 | GCP | tests/test-dojo-sheets-NONEXISTING.json:7 | GCP credential | open |
| HIGH | 100 | PrivateKey | tests/test-dojo-sheets-NONEXISTING.json:6 | PrivateKey credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:66 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding_with_blank_response.xml:54 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:54 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:58 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:53 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding_with_blank_response.xml:66 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:51 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:67 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:68 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding_with_blank_response.xml:58 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:49 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:123 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:132 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:129 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:131 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:182 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:176 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:189 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:115 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:102 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:110 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:109 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:114 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:196 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:249 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:246 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:251 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:89 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:361 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:78 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:91 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:351 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:82 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:258 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:348 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:282 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:84 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:199 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:201 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:99 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:299 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:368 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:345 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:366 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:331 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:100 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:329 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:95 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/one_finding.xml:106 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/burp/seven_findings.xml:326 | Wit credential | open |
| HIGH | 100 | Alchemy | unittests/scans/cyclonedx/cyclonedx_bom.xml:686 | Alchemy credential | open |
| HIGH | 100 | URI | unittests/scans/deepfence_threatmapper/secret_report.xlsx:2 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/deepfence_threatmapper/secret_report.csv:2 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Box | unittests/scans/dependency_check/PR6439.xml:35100 | Box credential | open |
| HIGH | 100 | Box | unittests/scans/dependency_check/PR6439.xml:30868 | Box credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:211 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:545 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:585 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:667 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:819 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:775 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:726 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:863 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/deptrack_npm_4.14.1.json:947 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/dependency_track/one_finding_ghsa_empty_aliases.json:22 | NpmToken credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_dedupe_uid_repro_scan2.fpr:455 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_dedupe_uid_repro_scan1.fpr:455 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_suppressed_with_comments.fpr:538 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_many_findings.xml:9624 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_many_findings.xml:9644 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/fortify_many_findings.xml:9623 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/hello_world.fpr:538 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/fortify/hello_world_no_metainfo.fpr:538 | JDBC credential | open |
| HIGH | 100 | URI | unittests/scans/gitlab_secret_detection_report/gitlab_secret_detection_report_3_vuln_v15.json:58 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Mailchimp | unittests/scans/gitleaks/data_many.json:17 | Mailchimp credential | open |
| HIGH | 100 | Github | unittests/scans/gitleaks/data_many.json:4 | Github credential | open |
| HIGH | 100 | Mailchimp | unittests/scans/gitleaks/data_many.json:16 | Mailchimp credential | open |
| HIGH | 100 | Github | unittests/scans/gitleaks/data_many.json:3 | Github credential | open |
| HIGH | 100 | URI | unittests/scans/gitlab_secret_detection_report/gitlab_secret_detection_report_3_vuln_v14.json:75 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Dockerhub | unittests/scans/hcl_asoc_sast/many_issues.xml:6348 | Dockerhub credential | open |
| HIGH | 100 | Dockerhub | unittests/scans/hcl_asoc_sast/one_issue.xml:691 | Dockerhub credential | open |
| HIGH | 100 | Dockerhub | unittests/scans/hcl_asoc_sast/many_issues.xml:4891 | Dockerhub credential | open |
| HIGH | 100 | Parsers | unittests/scans/jfrog_xray_api_summary_artifact/many_vulns.json:240 | Parsers credential | open |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:57547 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:57783 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:62674 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:64020 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:79968 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:86859 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:141648 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:153372 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:152953 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:154998 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:160440 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:169320 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:209105 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:227616 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/jfrog_xray_unified/very_many_vulns.json:229000 | URI credential | accepted (detector-noise) |
| HIGH | 100 | AWS | unittests/scans/kingfisher/many_findings.json:57 | AWS credential | open |
| HIGH | 100 | AWS | unittests/scans/kingfisher/one_finding.json:15 | AWS credential | open |
| HIGH | 100 | Wit | unittests/scans/microfocus_webinspect/issue_7690.xml:34029 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/microfocus_webinspect/issue_7690.xml:33942 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/microfocus_webinspect/issue_7690.xml:36010 | Wit credential | open |
| HIGH | 100 | Wit | unittests/scans/microfocus_webinspect/issue_7690.xml:34080 | Wit credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/damnvulnrablebank.json:1543 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/damnvulnrablebank.json:3836 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/damnvulnrablebank.json:5997 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/damnvulnrablebank.json:5996 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | Bitbar | unittests/scans/mobsf/mobsf_3_7_9.json:8 | Bitbar credential | open |
| HIGH | 100 | Bitbar | unittests/scans/mobsf/mobsf_3_7_9.json:281 | Bitbar credential | open |
| HIGH | 100 | URI | unittests/scans/mobsf/allsafe.json:965 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/mobsf/allsafe.json:1482 | URI credential | accepted (detector-noise) |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/android.json:3842 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/android.json:4487 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/android.json:4485 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/allsafe.json:6398 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/allsafe.json:9348 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/allsafe.json:9347 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/allsafe.json:9438 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/android.json:17125 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf/android.json:17124 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_empty.json:4684 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_empty.json:5279 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_empty.json:8593 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_empty.json:8592 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_one.json:4684 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_one.json:5279 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_one.json:8593 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_one.json:8592 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_full.json:4684 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_full.json:5279 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_full.json:8593 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_full.json:8592 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/mobsf_scorecard/dvba_4_0_7_android_full.json:8921 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | Wit | unittests/scans/nexpose/many_vulns.xml:154 | Wit credential | open |
| HIGH | 100 | AWS | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:1 | AWS credential | open |
| HIGH | 100 | AWS | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:2 | AWS credential | open |
| HIGH | 100 | AWS | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:3 | AWS credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0_without_githistory.jsonl:52 | PrivateKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0_without_githistory.jsonl:1 | PrivateKey credential | open |
| HIGH | 100 | AWS | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:6 | AWS credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0_without_githistory.jsonl:19 | PrivateKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:5 | PrivateKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:4 | PrivateKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:56 | PrivateKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:18 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | GoogleGeminiAPIKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:17 | GoogleGeminiAPIKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:23 | PrivateKey credential | open |
| HIGH | 100 | JWT | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:22 | JWT credential | open |
| HIGH | 100 | SlackWebhook | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:26 | SlackWebhook credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:24 | PrivateKey credential | open |
| HIGH | 100 | Github | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:15 | Github credential | open |
| HIGH | 100 | Gitlab | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:16 | Gitlab credential | open |
| HIGH | 100 | Github | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl:14 | Github credential | open |
| HIGH | 100 | NpmToken | unittests/scans/ossindex_devaudit/ossindex_devaudit_null_cwe.json:14 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/ossindex_devaudit/ossindex_devaudit_empty_cwe.json:14 | NpmToken credential | open |
| HIGH | 100 | NpmToken | unittests/scans/ossindex_devaudit/ossindex_devaudit_missing_cwe.json:14 | NpmToken credential | open |
| HIGH | 100 | URI | unittests/scans/osv_scanner/many_findings.json:2490 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/osv_scanner/many_findings.json:9775 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Stripe | unittests/scans/rusty_hog/gottingenhog_many_vulns.json:67 | Stripe credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:783 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:1189 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:2117 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:2974 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:2973 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:2946 | Gitlab credential | open |
| HIGH | 100 | Gitlab | unittests/scans/sarif/issue_10191.json:2947 | Gitlab credential | open |
| HIGH | 100 | Github | unittests/scans/secretlint/secretlint_many_vuln.json:77 | Github credential | open |
| HIGH | 100 | NpmToken | unittests/scans/snyk/all_projects_issue4277.json:6229 | NpmToken credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2588 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2590 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2592 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2581 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2582 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2586 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2575 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:2579 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:3788 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:3773 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings-1-unique_id_changed.html:3777 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-4-findings-3-to-aggregate.html:1063 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-4-findings-3-to-aggregate.html:1048 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-4-findings-3-to-aggregate.html:1052 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:357 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:359 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:361 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:350 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:351 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:355 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:356 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-rule-undefined.html:360 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2588 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2590 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2592 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2581 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2575 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2579 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2582 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:2586 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:3788 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:3773 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-6-findings.html:3777 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2537 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2539 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2541 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2530 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2528 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2532 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2531 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:2535 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:3737 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:3722 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-single-finding.html:3726 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:449 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:451 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:442 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:443 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:447 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:411 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:415 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:410 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:414 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:453 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table-with-whitespace.html:446 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:357 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:359 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:361 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:350 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:351 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:355 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:360 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-table-in-table.html:356 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29888 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29890 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29892 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29881 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29882 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29886 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:29885 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:34008 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:33997 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar-no-finding.html:33993 | JDBC credential | open |
| HIGH | 100 | URI | unittests/scans/sonarqube/sonar.html:8533 | URI credential | accepted (detector-noise) |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69344 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69346 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69348 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69337 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69338 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69342 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69326 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69330 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69327 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:69331 | JDBC credential | open |
| HIGH | 100 | URI | unittests/scans/sonarqube/sonar.html:79122 | URI credential | accepted (detector-noise) |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:88511 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:88496 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/scans/sonarqube/sonar.html:88500 | JDBC credential | open |
| HIGH | 100 | URI | unittests/scans/trufflehog/v3_github.json:2 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/scans/trufflehog/v3_git.json:2 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Dockerhub | unittests/scans/twistlock/scan_report_one_vuln.csv:2 | Dockerhub credential | open |
| HIGH | 100 | Dockerhub | unittests/scans/twistlock/scan_report_many_vuln.csv:2 | Dockerhub credential | open |
| HIGH | 100 | Github | unittests/scans/two_ms/many_findings.json:96 | Github credential | open |
| HIGH | 100 | Github | unittests/scans/two_ms/many_findings.json:99 | Github credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/trufflehog/v3_git.json:3 | PrivateKey credential | open |
| HIGH | 100 | PrivateKey | unittests/scans/trufflehog/v3_github.json:3 | PrivateKey credential | open |
| HIGH | 100 | Azure | unittests/scans/wiz/multiple_findings.csv:94 | Azure credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_one_vul.json:136 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:403 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:410 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:447 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:454 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:491 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:498 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:535 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:542 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:579 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:586 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:623 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:630 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:667 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:674 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:711 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:718 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_one_vul.json:129 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:359 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/scans/wizcli_iac/wizcli_iac_many_vul.json:366 | Postgres credential | open |
| HIGH | 100 | URI | unittests/test_reimport_false_positive_location.py:184 | URI credential | accepted (detector-noise) |
| HIGH | 100 | URI | unittests/test_reimport_false_positive_location.py:183 | URI credential | accepted (detector-noise) |
| HIGH | 100 | Gitlab | unittests/tools/test_gitlab_dast_parser.py:9 | Gitlab credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:115 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:119 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:130 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:65 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:69 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:80 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:341 | JDBC credential | open |
| HIGH | 100 | SonarCloud | unittests/tools/test_sonarqube_parser.py:384 | SonarCloud credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:326 | JDBC credential | open |
| HIGH | 100 | JDBC | unittests/tools/test_sonarqube_parser.py:330 | JDBC credential | open |
| HIGH | 100 | Postgres | unittests/tools/test_wizcli_iac_parser.py:28 | Postgres credential | open |
| HIGH | 100 | Postgres | unittests/tools/test_wizcli_iac_parser.py:20 | Postgres credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:608 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:489 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:1047 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:1737 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:1089 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:723 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:840 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:487 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:1536 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:605 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_true.yaml:1211 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:917 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1307 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1425 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:489 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:489 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1619 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1196 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_false_enforced_verified_jira_false.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:690 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:784 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:608 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:1089 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:549 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:608 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1695 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:1211 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2203 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:1047 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:1128 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:1813 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2321 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2591 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:1211 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:1047 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:1089 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2794 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:1222 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:1536 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:2946 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:1536 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_true.yaml:1737 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_import_with_push_to_jira_not_verified_enforced_verified_globally_true_enforced_verified_jira_false.yaml:1737 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3334 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3217 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3607 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3919 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4113 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3842 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4307 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3099 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:3725 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4697 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4815 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4230 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:4586 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5323 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5513 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5205 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5899 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5783 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:5590 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:6171 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:6750 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:6952 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:6364 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:6481 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7253 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7103 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7447 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7802 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:8030 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:8201 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7564 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:7934 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:8429 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:8525 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:8927 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:9390 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_groups_create_edit_update_finding.yaml:9567 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_group_by_with_push_all_but_no_groups_created.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_group_by_with_push_all_but_no_groups_created.yaml:324 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_group_by_with_push_all_but_no_groups_created.yaml:578 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_group_by_with_push_all_but_no_groups_created.yaml:707 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_group_by_with_push_all_but_no_groups_created.yaml:800 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1912 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:1953 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:488 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:2030 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_but_push_all.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:606 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1912 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1953 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:2226 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:2344 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:2461 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:2346 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:2825 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:3065 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:1043 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:1085 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:2586 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:2883 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:3470 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:1207 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:2689 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:3000 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:3634 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:3273 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:1447 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:3898 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2177 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:1852 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2420 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2760 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4035 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2557 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:3467 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:3065 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2317 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:2913 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:3872 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4173 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:4036 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:810 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:974 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4376 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:3420 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:3268 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:3497 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:3978 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:4517 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:4020 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4681 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_push_to_jira_minimum_high.yaml:1016 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:4559 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4529 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:4142 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:4681 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:4543 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:4884 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_with_push_to_jira.yaml:4406 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:5082 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:5036 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:4945 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:5113 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:5423 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:5594 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:5220 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:5636 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:5575 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:298 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:5758 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:5652 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:6022 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_no_push_to_jira_but_push_all_issues.yaml:6159 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:415 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6175 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6133 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_twice_push_to_jira.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6297 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:811 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:1017 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:975 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6698 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6836 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:6561 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7191 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7728 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7493 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7611 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7039 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7968 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:8091 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:1300 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:7851 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:8209 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_no_push_to_jira_reimport_push_to_jira_is_false_but_push_all_issues.yaml:8346 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:1439 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_import_with_groups_with_push_to_jira_is_false_but_push_all.yaml:1542 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:336 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:696 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:737 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:871 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1246 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1363 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1055 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:336 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1506 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:696 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:314 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1773 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:143 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:737 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:563 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:734 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1639 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:314 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:871 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:1055 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:1957 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1083 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:656 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:1513 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_status.yaml:1553 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1124 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:744 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:861 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1247 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:993 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_groups_then_reimport_empty_file_with_no_push_change_priority.yaml:2326 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:1312 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_update_individual_finding_with_no_push.yaml:1115 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1589 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1501 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:1838 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_reimport_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:690 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_keep_sync_push_finding_then_reimport_with_no_push.yaml:2259 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_reimport_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:784 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_reimport_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:549 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_reimport_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:1128 | Atlassian credential | open |
| HIGH | 100 | Atlassian | unittests/vcr/jira/JIRAImportAndPushTestApi.test_reimport_auto_create_context_fetches_all_objects_for_push_to_jira.yaml:1222 | Atlassian credential | open |

## IaC misconfigurations (Trivy misconfig)

| Severity | Risk | Rule | File:Line | Detail | Triage |
|---|---|---|---|---|---|
| CRITICAL | 99.3 | DS-0031 | Dockerfile.integration-tests-debian:88 | Secrets passed via `build-args` or envs or copied secret files | open |
| CRITICAL | 99.3 | DS-0031 | Dockerfile.nginx-alpine:98 | Secrets passed via `build-args` or envs or copied secret files | open |
| HIGH | 78.4 | DS-0029 | Dockerfile.integration-tests-debian:8 | 'apt-get' missing '--no-install-recommends' | open |
| HIGH | 78.4 | DS-0029 | Dockerfile.integration-tests-debian:52 | 'apt-get' missing '--no-install-recommends' | open |
| HIGH | 78.4 | DS-0029 | Dockerfile.integration-tests-debian:47 | 'apt-get' missing '--no-install-recommends' | open |
| HIGH | 78.4 | DS-0025 | Dockerfile.nginx-alpine:39 | 'apk add' is missing '--no-cache' | open |
| HIGH | 78.4 | DS-0002 | docker/Dockerfile.schema-snapshot | Image user should not be 'root' | open |

## Licences (Trivy license + policy)

| Licence | Package | File | Triage |
|---|---|---|---|
| Apache-2.0 | baseline-browser-mapping | docs/package-lock.json | accepted (permissive-licence) |
| Apache-2.0 | flexsearch | docs/package-lock.json | accepted (permissive-licence) |
| Apache-2.0 | quicklink | docs/package-lock.json | accepted (permissive-licence) |
| Apache-2.0 | thenby | docs/package-lock.json | accepted (permissive-licence) |
| BSD-2-Clause | esutils | docs/package-lock.json | accepted (permissive-licence) |
| BSD-2-Clause | regjsparser | docs/package-lock.json | accepted (permissive-licence) |
| BSD-3-Clause | invariant | docs/package-lock.json | accepted (permissive-licence) |
| BSD-3-Clause | source-map-js | docs/package-lock.json | accepted (permissive-licence) |
| BSD-3-Clause | defectdojo | components/yarn.lock | accepted (permissive-licence) |
| BlueOak-1.0.0 | @isaacs/cliui | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | glob | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | jackspeak | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | lru-cache | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | minimatch | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | package-json-from-dist | docs/package-lock.json | accepted (permissive-licence) |
| BlueOak-1.0.0 | path-scurry | docs/package-lock.json | accepted (permissive-licence) |
| CC-BY-4.0 | caniuse-lite | docs/package-lock.json | open |
| ISC | anymatch | docs/package-lock.json | accepted (permissive-licence) |
| ISC | cliui | docs/package-lock.json | accepted (permissive-licence) |
| ISC | electron-to-chromium | docs/package-lock.json | accepted (permissive-licence) |
| ISC | foreground-child | docs/package-lock.json | accepted (permissive-licence) |
| ISC | fs.realpath | docs/package-lock.json | accepted (permissive-licence) |
| ISC | get-caller-file | docs/package-lock.json | accepted (permissive-licence) |
| ISC | glob | docs/package-lock.json | accepted (permissive-licence) |
| ISC | glob-parent | docs/package-lock.json | accepted (permissive-licence) |
| ISC | graceful-fs | docs/package-lock.json | accepted (permissive-licence) |
| ISC | inflight | docs/package-lock.json | accepted (permissive-licence) |
| ISC | inherits | docs/package-lock.json | accepted (permissive-licence) |
| ISC | isexe | docs/package-lock.json | accepted (permissive-licence) |
| ISC | lru-cache | docs/package-lock.json | accepted (permissive-licence) |
| ISC | minimatch | docs/package-lock.json | accepted (permissive-licence) |
| ISC | minipass | docs/package-lock.json | accepted (permissive-licence) |
| ISC | once | docs/package-lock.json | accepted (permissive-licence) |
| ISC | picocolors | docs/package-lock.json | accepted (permissive-licence) |
| ISC | require-main-filename | docs/package-lock.json | accepted (permissive-licence) |
| ISC | semver | docs/package-lock.json | accepted (permissive-licence) |
| ISC | set-blocking | docs/package-lock.json | accepted (permissive-licence) |
| ISC | signal-exit | docs/package-lock.json | accepted (permissive-licence) |
| ISC | which | docs/package-lock.json | accepted (permissive-licence) |
| ISC | which-module | docs/package-lock.json | accepted (permissive-licence) |
| ISC | wrappy | docs/package-lock.json | accepted (permissive-licence) |
| ISC | y18n | docs/package-lock.json | accepted (permissive-licence) |
| ISC | yallist | docs/package-lock.json | accepted (permissive-licence) |
| ISC | yaml | docs/package-lock.json | accepted (permissive-licence) |
| ISC | yargs-parser | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @docsearch/css | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @docsearch/js | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/doks-core | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/images | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/inline-svg | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/seo | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/cli | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/code-frame | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/compat-data | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/core | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/generator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-annotate-as-pure | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-compilation-targets | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-create-class-features-plugin | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-create-regexp-features-plugin | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-define-polyfill-provider | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-globals | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-member-expression-to-functions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-module-imports | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-module-transforms | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-optimise-call-expression | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-plugin-utils | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-remap-async-to-generator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-replace-supers | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-skip-transparent-expression-wrappers | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-string-parser | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-validator-identifier | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-validator-option | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helper-wrap-function | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/helpers | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/parser | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-bugfix-firefox-class-in-computed-class-key | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-bugfix-safari-class-field-initializer-scope | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-bugfix-safari-id-destructuring-collision-in-function-expression | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-bugfix-v8-spread-parameters-in-optional-chaining | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-bugfix-v8-static-class-fields-redefine-readonly | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-proposal-private-property-in-object | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-syntax-import-assertions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-syntax-import-attributes | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-syntax-unicode-sets-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-arrow-functions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-async-generator-functions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-async-to-generator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-block-scoped-functions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-block-scoping | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-class-properties | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-class-static-block | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-classes | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-computed-properties | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-destructuring | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-dotall-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-duplicate-keys | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-duplicate-named-capturing-groups-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-dynamic-import | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-explicit-resource-management | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-exponentiation-operator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-export-namespace-from | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-for-of | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-function-name | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-json-strings | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-literals | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-logical-assignment-operators | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-member-expression-literals | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-modules-amd | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-modules-commonjs | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-modules-systemjs | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-modules-umd | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-named-capturing-groups-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-new-target | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-nullish-coalescing-operator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-numeric-separator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-object-rest-spread | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-object-super | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-optional-catch-binding | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-optional-chaining | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-parameters | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-private-methods | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-private-property-in-object | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-property-literals | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-regenerator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-regexp-modifiers | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-reserved-words | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-shorthand-properties | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-spread | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-sticky-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-template-literals | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-typeof-symbol | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-unicode-escapes | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-unicode-property-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-unicode-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/plugin-transform-unicode-sets-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/preset-env | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/preset-modules | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/template | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/traverse | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @babel/types | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @fullhuman/postcss-purgecss | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @jridgewell/gen-mapping | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @jridgewell/remapping | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @jridgewell/resolve-uri | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @jridgewell/sourcemap-codec | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @jridgewell/trace-mapping | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @nicolo-ribaudo/chokidar-2 | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @popperjs/core | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/bootstrap | docs/package-lock.json | accepted (permissive-licence) |
| MIT | @thulite/core | docs/package-lock.json | accepted (permissive-licence) |
| MIT | ansi-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | ansi-styles | docs/package-lock.json | accepted (permissive-licence) |
| MIT | autoprefixer | docs/package-lock.json | accepted (permissive-licence) |
| MIT | babel-plugin-polyfill-corejs2 | docs/package-lock.json | accepted (permissive-licence) |
| MIT | babel-plugin-polyfill-corejs3 | docs/package-lock.json | accepted (permissive-licence) |
| MIT | babel-plugin-polyfill-regenerator | docs/package-lock.json | accepted (permissive-licence) |
| MIT | balanced-match | docs/package-lock.json | accepted (permissive-licence) |
| MIT | binary-extensions | docs/package-lock.json | accepted (permissive-licence) |
| MIT | bootstrap | docs/package-lock.json | accepted (permissive-licence) |
| MIT | brace-expansion | docs/package-lock.json | accepted (permissive-licence) |
| MIT | braces | docs/package-lock.json | accepted (permissive-licence) |
| MIT | browserslist | docs/package-lock.json | accepted (permissive-licence) |
| MIT | camelcase | docs/package-lock.json | accepted (permissive-licence) |
| MIT | chokidar | docs/package-lock.json | accepted (permissive-licence) |
| MIT | clipboard | docs/package-lock.json | accepted (permissive-licence) |
| MIT | color-convert | docs/package-lock.json | accepted (permissive-licence) |
| MIT | color-name | docs/package-lock.json | accepted (permissive-licence) |
| MIT | commander | docs/package-lock.json | accepted (permissive-licence) |
| MIT | concat-map | docs/package-lock.json | accepted (permissive-licence) |
| MIT | convert-source-map | docs/package-lock.json | accepted (permissive-licence) |
| MIT | core-js-compat | docs/package-lock.json | accepted (permissive-licence) |
| MIT | cross-spawn | docs/package-lock.json | accepted (permissive-licence) |
| MIT | debug | docs/package-lock.json | accepted (permissive-licence) |
| MIT | decamelize | docs/package-lock.json | accepted (permissive-licence) |
| MIT | delegate | docs/package-lock.json | accepted (permissive-licence) |
| MIT | dependency-graph | docs/package-lock.json | accepted (permissive-licence) |
| MIT | emoji-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | escalade | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fdir | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fill-range | docs/package-lock.json | accepted (permissive-licence) |
| MIT | find-up | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fraction.js | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fs-extra | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fs-readdir-recursive | docs/package-lock.json | accepted (permissive-licence) |
| MIT | fsevents | docs/package-lock.json | accepted (permissive-licence) |
| MIT | function-bind | docs/package-lock.json | accepted (permissive-licence) |
| MIT | gensync | docs/package-lock.json | accepted (permissive-licence) |
| MIT | glob-all | docs/package-lock.json | accepted (permissive-licence) |
| MIT | gonzales-pe | docs/package-lock.json | accepted (permissive-licence) |
| MIT | good-listener | docs/package-lock.json | accepted (permissive-licence) |
| MIT | hasown | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-binary-path | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-core-module | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-extglob | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-fullwidth-code-point | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-glob | docs/package-lock.json | accepted (permissive-licence) |
| MIT | is-number | docs/package-lock.json | accepted (permissive-licence) |
| MIT | js-tokens | docs/package-lock.json | accepted (permissive-licence) |
| MIT | jsesc | docs/package-lock.json | accepted (permissive-licence) |
| MIT | json5 | docs/package-lock.json | accepted (permissive-licence) |
| MIT | jsonfile | docs/package-lock.json | accepted (permissive-licence) |
| MIT | lazysizes | docs/package-lock.json | accepted (permissive-licence) |
| MIT | lilconfig | docs/package-lock.json | accepted (permissive-licence) |
| MIT | locate-path | docs/package-lock.json | accepted (permissive-licence) |
| MIT | lodash | docs/package-lock.json | accepted (permissive-licence) |
| MIT | lodash.debounce | docs/package-lock.json | accepted (permissive-licence) |
| MIT | loose-envify | docs/package-lock.json | accepted (permissive-licence) |
| MIT | make-dir | docs/package-lock.json | accepted (permissive-licence) |
| MIT | minimist | docs/package-lock.json | accepted (permissive-licence) |
| MIT | modern-css-reset | docs/package-lock.json | accepted (permissive-licence) |
| MIT | ms | docs/package-lock.json | accepted (permissive-licence) |
| MIT | nanoid | docs/package-lock.json | accepted (permissive-licence) |
| MIT | node-releases | docs/package-lock.json | accepted (permissive-licence) |
| MIT | normalize-path | docs/package-lock.json | accepted (permissive-licence) |
| MIT | p-limit | docs/package-lock.json | accepted (permissive-licence) |
| MIT | p-locate | docs/package-lock.json | accepted (permissive-licence) |
| MIT | p-try | docs/package-lock.json | accepted (permissive-licence) |
| MIT | path-exists | docs/package-lock.json | accepted (permissive-licence) |
| MIT | path-is-absolute | docs/package-lock.json | accepted (permissive-licence) |
| MIT | path-key | docs/package-lock.json | accepted (permissive-licence) |
| MIT | path-parse | docs/package-lock.json | accepted (permissive-licence) |
| MIT | picomatch | docs/package-lock.json | accepted (permissive-licence) |
| MIT | pify | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss-cli | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss-load-config | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss-reporter | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss-selector-parser | docs/package-lock.json | accepted (permissive-licence) |
| MIT | postcss-value-parser | docs/package-lock.json | accepted (permissive-licence) |
| MIT | pretty-hrtime | docs/package-lock.json | accepted (permissive-licence) |
| MIT | purgecss | docs/package-lock.json | accepted (permissive-licence) |
| MIT | purgecss-whitelister | docs/package-lock.json | accepted (permissive-licence) |
| MIT | read-cache | docs/package-lock.json | accepted (permissive-licence) |
| MIT | readdirp | docs/package-lock.json | accepted (permissive-licence) |
| MIT | regenerate | docs/package-lock.json | accepted (permissive-licence) |
| MIT | regenerate-unicode-properties | docs/package-lock.json | accepted (permissive-licence) |
| MIT | regexparam | docs/package-lock.json | accepted (permissive-licence) |
| MIT | regexpu-core | docs/package-lock.json | accepted (permissive-licence) |
| MIT | regjsgen | docs/package-lock.json | accepted (permissive-licence) |
| MIT | require-directory | docs/package-lock.json | accepted (permissive-licence) |
| MIT | resolve | docs/package-lock.json | accepted (permissive-licence) |
| MIT | route-manifest | docs/package-lock.json | accepted (permissive-licence) |
| MIT | select | docs/package-lock.json | accepted (permissive-licence) |
| MIT | shebang-command | docs/package-lock.json | accepted (permissive-licence) |
| MIT | shebang-regex | docs/package-lock.json | accepted (permissive-licence) |
| MIT | slash | docs/package-lock.json | accepted (permissive-licence) |
| MIT | string-width | docs/package-lock.json | accepted (permissive-licence) |
| MIT | strip-ansi | docs/package-lock.json | accepted (permissive-licence) |
| MIT | supports-preserve-symlinks-flag | docs/package-lock.json | accepted (permissive-licence) |
| MIT | throttles | docs/package-lock.json | accepted (permissive-licence) |
| MIT | tiny-emitter | docs/package-lock.json | accepted (permissive-licence) |
| MIT | tinyglobby | docs/package-lock.json | accepted (permissive-licence) |
| MIT | to-regex-range | docs/package-lock.json | accepted (permissive-licence) |
| MIT | unicode-canonical-property-names-ecmascript | docs/package-lock.json | accepted (permissive-licence) |
| MIT | unicode-match-property-ecmascript | docs/package-lock.json | accepted (permissive-licence) |
| MIT | unicode-match-property-value-ecmascript | docs/package-lock.json | accepted (permissive-licence) |
| MIT | unicode-property-aliases-ecmascript | docs/package-lock.json | accepted (permissive-licence) |
| MIT | universalify | docs/package-lock.json | accepted (permissive-licence) |
| MIT | update-browserslist-db | docs/package-lock.json | accepted (permissive-licence) |
| MIT | util-deprecate | docs/package-lock.json | accepted (permissive-licence) |
| MIT | wrap-ansi | docs/package-lock.json | accepted (permissive-licence) |
| MIT | yargs | docs/package-lock.json | accepted (permissive-licence) |
| SEE LICENSE IN README | scss-parser | docs/package-lock.json | open |

## Triage decisions

| State | Rule | Reason | Expires | Finding |
|---|---|---|---|---|
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | detector-noise | documentation example or commit-hash collision, not a credential | 2027-03-27 | URI credential |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | Apache-2.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BSD-2-Clause |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | Apache-2.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BSD-3-Clause |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BlueOak-1.0.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | Apache-2.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BSD-2-Clause |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BSD-3-Clause |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | Apache-2.0 |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | MIT |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | ISC |
| accepted | permissive-licence | permissive licence approved for internal and distributed use | 2027-12-27 | BSD-3-Clause |

## Remediation plan

Applied in this pull request where marked automatic.

| Action | Target | From → To | Mode |
|---|---|---|---|
| secret | unittests/scans/github_secrets_detection_report/github_secrets_detection_report_many_vul.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/kingfisher/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/kingfisher/one_finding.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/noseyparker/noseyparker_0_22_0.jsonl | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/rusty_hog/gottingenhog_many_vulns.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/rusty_hog/gottingenhog_many_vulns.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/secretlint/secretlint_many_vuln.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/secretlint/secretlint_many_vuln.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/talisman/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/talisman/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/talisman/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/talisman/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/talisman/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_git.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_git_repeated_commits.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_git_repeated_commits.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_git_repeated_commits.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_git_repeated_commits.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/trufflehog/v3_github.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/two_ms/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/two_ms/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/two_ms/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | unittests/scans/two_ms/many_findings.json | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.override.integration_tests.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.override.integration_tests.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.override.integration_tests.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.override.integration_tests.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| secret | docker-compose.yml | remove the literal from the tree, load it from the environment, then rotate the credential at the provider | manual |
| … | 590 more actions omitted | | |

## Scanner status

| Scanner | Result |
|---|---|
| trivy_main | ok |
| trivy_config | ok |
| trivy_license | ok |
| trivy_image | **failed**: base: artifact: unable to initialize container image: unable to find the specified image "base" in ["remote"]: 1 error occurred: 	* remote error: GET https://index.docker.io/v2/library/base/manifests/latest: UNAUTHORIZED: authentication required; [map[Action:pull Class: Name:library/base Type:repository]]; build: ifact: unable to initialize container image: unable to find the specified image "build" in ["remote"]: 1 error occurred: 	* remote error: GET https://index.docker.io/v2/library/build/manifests/latest: UNAUTHORIZED: authentication required; [map[Action:pull Class: Name:library/build Type:repository]]; development: nitialize container image: unable to find the specified image "development" in ["remote"]: 1 error occurred: 	* remote error: GET https://index.docker.io/v2/library/development/manifests/latest: UNAUTHORIZED: authentication required; [map[Action:pull Class: Name:library/development Type:repository]] |
| trufflehog | ok |
| semgrep | ok |
| dependabot | **failed**: dependabot alerts unavailable: {"message":"Dependabot alerts are disabled for this repository.","documentation_url":"https://docs.github.com/rest/dependabot/alerts#list-dependabot-alerts-for-a-repository","status":"403"} |
| zap | skipped: no DAST target in config/repos.yaml for this repository |

_Generated by secstack. Scanner verdicts and model judgement are kept apart: nothing here is dismissed because the risk engine disagrees._
