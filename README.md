# Workout Log Bulk Deleter Bookmarklet

Automatically clicks row delete buttons and modal confirmation buttons on table-based workout logs, then steps backward through previous months (stopping after 6 empty months or when no previous-month button is found).

> **Warning:** Deleted items may not be recoverable. Use with care.

## Easy Install (Drag & Drop)
1. Open the **[Bookmarklet Install Page](https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/)**.
2. Drag **Delete Workout Logs** onto your browser's bookmarks bar.

## Manual Install
1. Create a new bookmark in your browser and name it **Delete Workout Logs**.
2. Copy the code below and paste it as the bookmark's **URL**:

```javascript
javascript:(async function(){const sleep=ms=>new Promise(r=>setTimeout(r,ms));if(!confirm('Bulk Delete Workout Logs: This will automatically delete visible table rows and step through up to 6 empty prior months. Continue?'))return;let emptyMonths=0;console.log('Starting workout log delete...');while(emptyMonths<6){const rows=Array.from(document.querySelectorAll('table tr')).filter(tr=>tr.querySelector('td'));let delTarget=null;for(const r of rows){const icon=r.querySelector('.fa-trash, .fa-trash-alt, .fa-trash-can, [class*="trash" i], [title*="Delete" i], [aria-label*="Delete" i]');if(icon){delTarget=icon.closest('button, a')||icon;break;}}if(delTarget){emptyMonths=0;delTarget.click();await sleep(80);const confirmBtns=Array.from(document.querySelectorAll('.modal button, .modal a, [role="dialog"] button, .swal2-confirm, button'));const yesBtn=confirmBtns.find(b=>/^(yes|delete|confirm|ok)$/i.test(b.innerText.trim())&&b.offsetParent!==null);if(yesBtn){yesBtn.click();await sleep(150);}else{console.warn('Confirmation button not found. Stopping.');break;}}else{const monthHeader=Array.from(document.querySelectorAll('button, a, span, div, h2, h3')).find(el=>/^(January|February|March|April|May|June|July|August|September|October|November|December)\s+\d{4}$/i.test(el.innerText.trim()));const navRoot=monthHeader?monthHeader.parentElement:document;const prevIcon=navRoot.querySelector('.fa-chevron-left, .fa-angle-left, [class*="chevron-left" i], [class*="angle-left" i], [title*="Previous" i], [aria-label*="Previous" i]')||document.querySelector('.fa-chevron-left, .fa-angle-left');const prevBtn=prevIcon?(prevIcon.closest('button, a')||prevIcon):null;if(prevBtn){emptyMonths++;console.log('Month clear. Moving to previous month...');prevBtn.click();await sleep(250);}else{console.log('Previous month arrow not found. Finished.');break;}}}alert('Bulk deletion stopped or completed.');})();