


## KR


```mermaid
graph TB

subgraph branch-merge
  merge-event["PR merged"]
  mainm["main branch merge"]
  devm["dev branch merge"]
end 

subgraph devinit["로컬 개발환경"]
  subgraph execute["Local Dev 실행"]
    cmd["python s2n --config... \"]
  end
end

subgraph .envs
  subgraph python
   .venv
  end
  subgraph dev["DVWA 실행환경"]
    Dockerfile
    docker-compose
    run-dev-dvwa.sh
    stop-dev-dvwa.sh
  end
  subgraph scripts
    run_dvwa.sh
    setup_venv.sh
    stop_dvwa.sh
  end
end

subgraph s2npy["@/s2n"]
    s2nscanner["pkg files... <br/> /plugins/*, /report/*, http/*, ..."]
end

subgraph github["@/.github"]
    subgraph workflow
        cicd.yml
    end
    pull-request-template.md
end 

subgraph s2ntest["@/test"]
    conftest.py
    subgraph pytest.ini
        pytest_ini
        test_csrf_plugin.py
        test_xss_plugin.py
        test_oscommand_plugin.py
    end
    conftest.py --> pytest.ini
    pytest_ini --> test_csrf_plugin.py
    pytest_ini --> test_xss_plugin.py
    pytest_ini --> test_oscommand_plugin.py
end

subgraph root-1lv ["@/*"]
 subgraph pypkg-config
    pyproject.toml
    requirements.txt
  end
      subgraph docs.github
       README.ko.md
       README.md
    end
end

 subgraph dply["@/deploy"]
        subgraph dev.yml
          dev_deploy["dev 브랜치 병합 시, dev 환경 private 패키지 배포"]
        end
        subgraph prod.yml
          prod_deploy["main 브랜치 병합 시, PyPi 공개 패키지 배포"]
        end
  end

subgraph deployed
  subgraph dev-dply
    dev-deployed["github packages private 배포"]
  end
  subgraph prd-dply
    prd-deployed["PyPi 공개 배포"]
  end
end

subgraph docs["@/docs"]
    interfaces.en.md
    interfaces.ko.md
end

devinit --> python
devinit --> scripts
scripts --> python
python --> dev
.envs --> s2npy


merge-event --> mainm
merge-event --> devm

mainm --> prod.yml
devm --> dev.yml
prod.yml --> github
dev.yml --> github
github --> s2npy
github --> pypkg-config
s2npy --> s2ntest
pypkg-config --> build
build --> s2ntest
s2ntest --> deployed


style branch-merge fill:#fc421b
style deployed fill:#0022FF

```