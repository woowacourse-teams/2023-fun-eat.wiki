<h2>브랜치 역할</h2>


브랜치 이름 | 브랜치 역할 | 브랜치 규칙
-- | -- | --
main | 배포 브랜치 | 이 브랜치에 올라오는 코드는 정상 작동해야 된다.
develop | 개발 브랜치 | main 브랜치에서 파생된 브랜치. merge commit
feature | 기능 개발 브랜치 | develop 브랜치에서 파생되어 기능 개발을 하는 브랜치. squash merge
fix | 기능 수정 브랜치 | develop 브랜치에서 파생되어 기능 수정을 하는 브랜치. squash merge
hotfix | 버그 수정 브랜치 | main 브랜치에서 파생되어 급한 버그를 고치는 브랜치


<h2>커밋 컨벤션</h2>
<p>브랜치: <strong>feat/issue-#이슈번호 | fix/issue-#이슈번호</strong></p>
<pre><code class="language-jsx">//ex)
feat: 어떤 기능 추가
</code></pre>
<h2>롤백 대응</h2>
<p>main 과 develop 브랜치가 서로 커밋 이력이 같게 최신화 유지</p>
<p>롤백 필요 시</p>
<ol>
<li>안정화 된 커밋 이력으로 롤백 후 main 배포</li>
<li>develop 브랜치에서 이슈 대응 후 재배포 후 main 배포</li>
</ol>

[깃 실습 미션 링크](https://github.com/xodms0309/funeat-git-mission)