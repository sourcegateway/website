{{- /* Static header */ -}}
# {{ .Site.Title }}: Secure access to Git and object storage for sandboxes

> Source Gateway is a pull-through cache and forward proxy for Kubernetes Pods and Agent Sandboxes. It gives Kubernetes workloads policy-controlled access to Git repositories and GCS or S3-compatible object storage using Kubernetes ServiceAccounts, without sharing credentials.

- Website: {{ .Site.BaseURL }}
- GitHub: https://github.com/sourcegateway/sourcegateway
- LLMs.txt: {{ .Site.BaseURL }}llms.txt

## Documentation
{{ with .Site.GetPage "/docs" }}
{{- range .RegularPages }}
- [{{ .Title }}]({{ .Permalink | strings.TrimRight "/" }}.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}
{{ range .Sections }}
### {{ .Title }}
{{ with .Description }}
> {{ . }}
{{ end }}
{{- range .Pages }}
- [{{ .Title }}]({{ .Permalink | strings.TrimRight "/" }}.md){{ with .Description }}: {{ . }}{{ end }}
{{- end }}
{{ end }}
{{- end }}
---

Tip: Append `.md` to any page URL to get the Markdown version.
