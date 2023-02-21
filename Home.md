Welcome to the architecture-and-reference-framework wiki!

## Actions - Notes and Examples

Download the artifact
```yml
jobs:
  # As per: https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts
  page:
    name: Download artifact
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download ARF
        uses: actions/download-artifact@v3
#         with:
#           name: arf-build--${{ env.date }}
      - name: Print the final result
        shell: bash
        run: |
          ls -la
          ls ./arf-build
          value=`cat ./arf-build/arf.html`
          echo The result is $value
```
It complements the [Build action](https://github.com/skounis/architecture-and-reference-framework/blob/main/.github/workflows/make.yml)