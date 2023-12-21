# 📌 FAQ
## ✔️ 게시물 글쓰기
* 하단 등록 버튼 클릭 시 글쓰기 페이지로 넘어감

### 💻 code
<details>
<summary>FaqController.java</summary>

```java

<!-- FaqController.java 50번째 줄 -->
@Controller
@RequestMapping("/board/faq")
public class FaqController {

    @Setter(onMethod_ = @Autowired)
    private FaqService service;

    // 게시물 등록
    @PostMapping(path="/write", params={"title", "content", "writer", "category"})
    String write(FaqDTO dto, RedirectAttributes rttrs) throws ControllerException{
        log.trace("write({}, {}) invoked.", dto, rttrs);

        try{
            Objects.requireNonNull(dto);

            if(this.service.write(dto)){
                rttrs.addAttribute("result", "true");
                rttrs.addAttribute("seq", dto.getSeq());
            } // if

            return "redirect:/board/cs/faq/list";

        } catch (Exception e) {
            throw new ControllerException(e);
        } // try-catch
    } // write
}

``` 

</details>
<details>
<summary>FaqServiceImpl.java</summary>

```java

<!-- FaqServiceImpl.java 47번째 줄 -->

@Service("faqService")
public class FaqServiceImpl implements FaqService, InitializingBean, DisposableBean {

    @Setter(onMethod_ = {@Autowired})
    private FaqMapper dao;

    private static final int PAGE_SIZE = 10;

    // 게시물 등록
    @Override
    public Boolean write(FaqDTO dto) throws ServiceException {
        log.trace("write({}) invoked.", dto);
        try{
            return(this.dao.insert(dto) == 1);
        } catch(Exception e){
            throw new ServiceException(e);
        } // try-catch
    } // register
}

``` 

</details>
<details>
<summary>FaqMapper.xml</summary>

```xml

<!-- FaqMapper.xml 28번째 줄 -->
<mapper namespace="org.zerock.seoulive.board.faq.mapper.FaqMapper">
    <insert id ="insert">
        <selectKey keyProperty="seq" order="AFTER" resultType="int">
            SELECT "TBL_FAQ_SEQ".CURRVAL FROM dual
        </selectKey>

        INSERT INTO tbl_faq(title, content, writer, category)
            VALUES(#{title}, #{content}, #{writer}, #{category})
    </insert>
</mapper>

``` 

</details>
<details>
<summary>write.jsp</summary>

```jsp

<!-- write.jsp 46번째 줄 -->
<div class="board_write_wrap">
    <form action="/board/cs/faq/write" method="post">
        <fieldset class="board_write_box">
            <legend class="hide">게시글 등록</legend>
            <input type="hidden" name="seq">
            <div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="category">카테고리 선택</label>
                    </div>
                    <div class="input_box col2">
                        <select name="category">
                            <option value="카테고리1">카테고리1</option>
                            <option value="카테고리2">카테고리2</option>
                            <option value="카테고리3">카테고리3</option>
                        </select>
                    </div>
                </div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="title">제목</label>
                    </div>
                    <div class="input_box col2">
                        <input class="b_input" type="text" name="title" required>
                    </div>
                </div>
                <div class="row">
                        <div class="title_box col1">
                            <label for="writer">작성자</label>
                        </div>
                        <div class="input_box col2">
                            <input class="b_input" type="text" name="writer">
                        </div>
                </div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="content">내용</label>
                    </div>
                    <div class="input_box col2">
                        <textarea name="content"  cols="60" rows="10" required></textarea>
                    </div>
                </div>
            </div>
            <div class="button_wrap">
                <ul class="button_box">
                    <li><button type="submit" id="submitBtn">등록</button></li>
                    <li><button type="button" id="listBtn">목록</button></li>
               </ul>
            </div>
        </fieldset>
    </form>
</div>

``` 

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-write-2023-11-16-17_51_40](https://github.com/sejungahn/seoulive/assets/80434780/ab7c67fa-0e73-4dfd-8c5e-a52cdb4d0737)

</details>

------

## ✔️ 게시판 게시글 목록 조회
* FAQ 메뉴 클릭 시 첫 화면으로 보여지는 목록 조회 

### 💻 code
<details>
<summary>FAQController.java</summary>

```java

<!-- FAQController.java 35번째 줄 -->
@Controller
@RequestMapping("/board/faq")
public class FaqController {

    @Setter(onMethod_ = @Autowired)
    private FaqService service;

    // 목록 조회
    @GetMapping(value = "/list")
    void list(FaqCriteria cri, Model model) throws ControllerException {
        log.trace("list({} ,{}) invoked", cri, model);
        try {
            List<FaqVO> list = this.service.getList(cri);
            model.addAttribute("__LIST__", list);

            FaqPageDTO pageDTO = new FaqPageDTO(cri, this.service.getTotal(cri));
            model.addAttribute("pageMaker", pageDTO);
        } catch (Exception e){
            throw new ControllerException(e);
        } // try-catch
    } // list
}

``` 

</details>

<details>
<summary>FaqServiceImpl.java</summary>

```java

<!-- FaqServiceImpl.java 34번째 줄-->
@Service("faqService")
public class FaqServiceImpl implements FaqService, InitializingBean, DisposableBean {

    @Setter(onMethod_ = {@Autowired})
    private FaqMapper dao;

    // 목록 얻기
    @Override
    public List<FaqVO> getList(FaqCriteria cri) throws ServiceException {
        log.trace("getList({}) invoked.", cri);

        try{
            return this.dao.selectList(cri);
        } catch(Exception e){
            throw new ServiceException(e);
        } // try-catch
    } // getList
}

```
</details>

<details>
<summary>FaqMapper.xml</summary>

```xml

<!-- FaqMapper.xml 9번째 줄 -->
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="org.zerock.seoulive.board.faq.mapper.FaqMapper">
    
    // 목록 조회
    <select id="selectList" resultType="org.zerock.seoulive.board.faq.domain.FaqVO">
        SELECT
        rownum,
        t.seq, t.writer, t.title, t.content, t.category, t.write_date
        FROM
        tbl_faq t
        <where>
            <if test="category != null and category != ''">
                t.category = #{category}
            </if>
            <if test="category == null">
                1=1
            </if>
        </where>
        ORDER BY t.write_date ASC
        OFFSET (#{currPage} - 1) * #{amount} ROWS
        FETCH NEXT #{amount} ROWS ONLY
    </select>
</mapper>

```

</details>

<details>
<summary>list.jsp</summary>

```jsp

<!--list.jsp 166번째 줄-->
<div class="topic_wrap">
    <input type="hidden" name="category" value="${ __BOARD__.category }">
    <c:forEach var="faqVO" items="${__LIST__}">
        <div class="topic">
            <!-- 내용 생략 -->
            <div class="open">
                <h2 class="question">
                    <span class="cate">[${faqVO.category}]</span> ${faqVO.title}
                </h2>
                <!-- 내용 생략 -->
                <span class="faq-t"></span>
            </div>
            <p class="answer">
                ${faqVO.content}
            </p>
        </div>
    </c:forEach>
</div>

```

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-list-2023-11-16-17_52_57](https://github.com/sejungahn/seoulive/assets/80434780/102b7883-b754-490c-9551-964be0078ec5)

</details>

------

## ✔️ 게시물 수정 및 업데이트
* 게시물 목록에서 각 게시물 오른쪽에 위치한 수정 버튼 클릭시 페이지 이동 수정 후 업데이트
### 💻 code
<details>
<summary>FaqController.java</summary>

```java

<!-- FaqController.java 76번째 줄 -->

@Controller
@RequestMapping("/board/faq")
public class FaqController {

    @Setter(onMethod_ = @Autowired)
    private FaqService service;

    // 특정 게시물 수정
    @GetMapping(path={ "/modify" }, params = "seq")
    void get(@RequestParam("seq") Integer seq, Model model)
            throws ControllerException {
        log.trace("get() invoked.");

        try {
            FaqVO vo = this.service.get(seq);

            model.addAttribute("__BOARD__", vo);
        } catch(Exception e) {
            throw new ControllerException(e);
        } // try-catch
    } // get

    // 특정 게시물 업데이트 (UPDATE)
    @PostMapping("/modify")
    String modify(FaqDTO dto, Integer currPage, RedirectAttributes rttrs)
            throws ControllerException {
        log.trace("modify({}, {}) invoked.", dto, currPage);

        try {   // 전송파라미터 필요 (title, content, writer, category)
            Objects.requireNonNull(dto);
            rttrs.addAttribute("currPage", currPage);

            if(this.service.modify(dto)) {  // if success
                rttrs.addAttribute("result", "true");
                rttrs.addAttribute("seq", dto.getSeq());
            } // if

            return "redirect:/board/cs/faq/list";
        } catch(Exception e) {
            throw new ControllerException(e);
        } // try-catch
    } // modify
}

``` 

</details>

<details>
<summary>FaqServiceImpl.jsp</summary>

```java

<!-- FaqServiceImpl.jsp 59번째 줄 -->
@Service("faqService")
public class FaqServiceImpl implements FaqService, InitializingBean, DisposableBean {

    @Setter(onMethod_ = {@Autowired})
    private FaqMapper dao;

    private static final int PAGE_SIZE = 10;

    // 게시물 수정 상세
    @Override
    public FaqVO get(Integer seq) throws ServiceException {
        log.trace("get({}) invoked.", seq);
        try {
            return this.dao.select(seq);
        } catch(Exception e) {
            throw new ServiceException(e);
        } // try-catch
    }

    // 게시물 수정
    @Override
    public Boolean modify(FaqDTO dto) throws ServiceException {
        log.trace("modify({}) invoked.", dto);

        try{
            return(this.dao.update(dto) == 1);
        } catch(Exception e){
            throw new ServiceException(e);
        } // try-catch
    } // modify
}

``` 

</details>

<details>
<summary>FaqMapper.xml</summary>

```xml

<!-- FaqMapper.xml 45번째 줄 -->
<mapper namespace="org.zerock.seoulive.board.faq.mapper.FaqMapper">
    <update id="update">
        UPDATE tbl_faq
        SET
            title = #{title},
            content = #{content},
            writer = #{writer},
            category = #{category},
            modify_date = current_date
        WHERE
            seq = #{seq}
    </update>
</mapper>

```

</details>

<details>
<summary>modify.jsp</summary>

```jsp

<!-- modify.jsp 47번째 줄 -->
<div class="board_write_wrap">
    <form action="/board/cs/faq/modify" method="post">
        <fieldset class="board_write_box">
            <legend class="hide">게시글 수정</legend>
            <input type="hidden" name="currPage" value="${ param.currPage }">
            <input type="hidden" name="seq" value="${ __BOARD__.seq }">
            <input type="hidden" name="writer" value="${ __BOARD__.writer }">
            <div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="category">카테고리</label>
                    </div>
                    <div class="input_box col2">
                        <select name="category">
                            <option <c:if test="${__BOARD__.category =='카테고리1'}"> selected </c:if>  value="카테고리1">카테고리1</option>
                            <option <c:if test="${__BOARD__.category =='카테고리2'}"> selected</c:if> value="카테고리2">카테고리2</option>
                            <option <c:if test="${__BOARD__.category =='카테고리3'}"> selected</c:if> value="카테고리3">카테고리3</option>
                        </select>
                    </div>
                </div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="title">제목</label>
                    </div>
                    <div class="input_box col2">
                        <input class="b_input" type="text" name="title" value="${__BOARD__.title}">
                    </div>
                </div>
                <div class="row">
                    <div class="title_box col1">
                        <label for="writer">작성자</label>
                    </div>
                    <div class="input_box col2">
                        ${__BOARD__.writer}
                    </div>
                </div>

                <div class="row">
                    <div class="title_box col1">
                        <label for="content">내용</label>
                    </div>
                    <div class="input_box col2">
                            <textarea name="content"  cols="60" rows="10">${__BOARD__.content}</textarea>
                    </div>
                </div>
            </div>
            <!-- 내용 생략 -->
        </fieldset>
    </form>
</div>

```

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-modify-2023-11-16-17_51_26](https://github.com/sejungahn/seoulive/assets/80434780/82391b36-acf3-4b87-acf5-e350db171e63)

</details>

----

## ✔️ 게시글 여러개 한번에 삭제
* 게시글 마다 있는 체크 박스를 여러개 클릭 후 하단 삭제 버튼을 누르면 alert창에 글번호와 함께 삭제 여부확인

### 💻 code
<details>
<summary>FaqController.java</summary>

```java

<!-- FaqController.java 113번째 줄 -->
@Controller
@RequestMapping("/board/faq")
public class FaqController {

    @Setter(onMethod_ = @Autowired)
    private FaqService service;

    // 게시물 삭제 (DELETE)
    @ResponseBody
    @RequestMapping(value="/remove", method = RequestMethod.POST, produces="text/plain;charset=UTF-8")
    void remove(Integer currPage, @RequestParam("seq") List<String> seq, RedirectAttributes rttrs)
            throws ControllerException {
        log.trace("remove({}, {}) invoked.", currPage, seq);

        try {

            rttrs.addAttribute("currPage", currPage);
            for(String seqNum : seq){
                Integer removeSeq = Integer.valueOf(seqNum);
                if(this.service.remove(removeSeq)) { // if success
                    rttrs.addAttribute("result", "true");
                    rttrs.addAttribute("seq", removeSeq);
                } // if
            }

        } catch(Exception e) {
            throw new ControllerException(e);
        } // try-catch
    } // remove
}

```

</details>

<details>
<summary>FaqServiceImpl.java</summary>

```java

<!-- FaqServiceImpl.java 83번째 줄 -->
@Service("faqService")
public class FaqServiceImpl implements FaqService, InitializingBean, DisposableBean {

    @Setter(onMethod_ = {@Autowired})
    private FaqMapper dao;  

    // 게시물 삭제
    @Override
    public Boolean remove(Integer seq) throws ServiceException {
        log.trace("remove({}) invoked.", seq);

        try{
            return (this.dao.delete(seq) == 1);
        } catch(Exception e){
            throw new ServiceException(e);
        } // try-catch
    } // remove
}

```

</details>

<details>
<summary>FaqMapper.xml</summary>

```xml

<!-- FaqMapper.xml 41번째 줄-->
<?xml version="1.0" encoding="UTF-8"?>

<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="org.zerock.seoulive.board.faq.mapper.FaqMapper">
    <delete id="delete">
        DELETE FROM tbl_faq WHERE seq = #{seq}
    </delete>
</mapper>


```

</details>

<details>
<summary>list.jsp</summary>

```jsp
<!-- list.jsp 38번째줄 -->
// 삭제 버튼 클릭 시 삭제
$(document).on('click', '#removeBtn', function(e) {
    let cnt = $("input[name='article_chk']:checked").length;
    var seq = [];
    $("input[name='article_chk']:checked").each(function() {
        seq.push($(this).val());
    });

    if(cnt == 0){
        alert("선택된 글이 없습니다.");
    } else{
        if(confirm("선택한 글을 삭제하시겠습니까?")){
            $.ajax ({
                type: 'POST',
                url: '/board/faq/remove',
                traditional: true,
                data: {
                    seq : seq
                },
                success: function(result){
                    alert("선택된 글이 정상적으로 삭제되었습니다.");
                    location.reload();
                },
                error: function(xhr, status, error) {
                    alert(error);
                }
            });
        }
    }
});

```

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-list-2023-11-16-11_56_27](https://github.com/sejungahn/seoulive/assets/80434780/91b7ee84-3e5c-4f01-b10c-8b43d8789faa)

</details>

-----

## ✔️ 글 제목 클릭 시 글 내용 노출
* 게시물 제목을 클릭하면 게시물 내용이 바로 보임 토글로 보였다 안보였다 함.
### 💻 code
<details>
<summary>faq.js</summary>

```js

$(function(){
    // list faq 아코디언
    $(document).on('click','.topic .question', function (){
        $(this).each(function(){
            $(this).click(function(e){
                e.preventDefault(e); //이벤트 해제
                let elem = $(this).parents().next('p');
                if(elem.prev().hasClass('active')){ // active 클래스 유무 확인
                    elem.prev().removeClass('active');
                    $(this).siblings('span').removeClass('faq-o').addClass('faq-t');
                    elem.stop().slideUp();
                } else{
                    elem.prev().addClass('active');
                    $(this).siblings('span').removeClass('faq-t').addClass('faq-o');
                    elem.stop().slideDown();
                }
            });
        });
    });
});

```

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-list-2023-11-16-17_52_57 복사본](https://github.com/sejungahn/seoulive/assets/80434780/5d9acd81-b3cd-45f3-b37b-9f3e6ece74d2)

</details>

-----

## ✔️ 카테고리 메뉴 탭 클릭 시 해당 카테고리 게시물만 노출
* 탭 클릭시 해당 카테고리만 페이지 새로고침 안되고 노출됨

### 💻 code
<details>
<summary>list.jsp</summary>
    
```jsp

<!-- list.jsp 82번째줄 -->
// 카테고리 검색 기능
$('.category_box ul li a').click(function(e) {
    e.preventDefault();
    $('.category_box ul li a').removeClass('active');
    $(this).addClass('active');
    var category = $(this).data('id');
    var currPage = "${pageMaker.cri.currPage}";
    if (currPage == 1){
        searchByCategory(category, currPage);
    } else {
        searchByCategory(category, 1);
    }
});

// 카테고리 검색 및 페이지 로딩
function searchByCategory(category, page) {
    // 전체를 클릭했을 경우 카테고리 값을 null로 설정
    if (category === "전체") {
        category = null;
    }
    $.ajax({
        type: 'GET',
        url: '/board/faq/list',
        data: {
            category: category,
            currPage: page
        },
        cache : false,
        success: function(result) {
            $('.topic_wrap').html($(result).find('.topic'));
            $('.paging_wrap').html($(result).find('.paging_box'));
        },
        error: function(xhr, status, error) {
            console.error(error);
        }
    });
}

```

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-list-2023-11-16-17_51_01](https://github.com/sejungahn/seoulive/assets/80434780/cf391d5e-5d08-4a43-af78-1809dc1f37aa)

</details>

-------

## ✔️ 페이지 넘기기
* 게시물이 10개가 넘어가면 화면에 노출이 되지 않고 페이지를 넘어가야함
* 편리를 위해 이전페이지 다음페이지 버튼 제공 
* 페이지 또한 새로고침 되지 않고 클릭 시 바로 화면에 나타남

### 💻 code
<details>
<summary>list.jsp</summary>

```jsp

<!-- list.jsp 70번째 줄 -->
// 페이지 클릭 이벤트 처리
$(document).on('click', '.paging_box li a', function(e) {
    e.preventDefault();
    var selectedPageNum = $(this).text();
    var category = $('.category_box ul li a.active').data('id');
    searchByCategory(category, selectedPageNum);  // 함수 호출
});

<!-- list.jsp 96번째 줄 -->
function searchByCategory(category, page) {
    // 전체를 클릭했을 경우 카테고리 값을 null로 설정
    if (category === "전체") {
        category = null;
    }
    $.ajax({
        type: 'GET',
        url: '/board/faq/list',
        data: {
            category: category,
            currPage: page
        },
        cache : false,
        success: function(result) {
            $('.topic_wrap').html($(result).find('.topic'));
            $('.paging_wrap').html($(result).find('.paging_box'));
        },
        error: function(xhr, status, error) {
            console.error(error);
        }
    });
}

<!-- list.jsp 190번째 줄 -->
<div class="paging_wrap">
    <div class="paging_box">
        <ul>
        <c:if test="${pageMaker.prev}">
            <li class="prev pager">
                <a href="?currPage=${pageMaker.startPage -1}>" title="이전 페이지로 이동하기"><i class="fas fa-chevron-left"></i></a></li>
        </c:if>
        <c:forEach var="pageNum" begin="${pageMaker.startPage}" end="${pageMaker.endPage}">
            <li>
                <a class="${pageMaker.cri.currPage == pageNum ? 'active' : ''}">
                    ${pageNum}
                </a>
            </li>
        </c:forEach>
        <c:if test="${pageMaker.next}">
            <li class="next pager">
                <a href="?currPage=${pageMaker.endPage + 1}" title="다음 페이지로 이동하기"><i class="fas fa-chevron-right"></i></a></li>
        </c:if>
        </ul>
    </div>
</div>

```

</details>

----

## ✔️ Session 유무에 따라 수정, 삭제버튼 노출
* 로그인 이전에는 버튼을 노출하지 않고, 로그인 했을 때는 수정, 삭제 버튼을 노출함
### 💻 code
<details>
<summary>list.jsp</summary>

```jsp

<!-- list.jsp 166번째 줄 !-->
    <div class="topic_wrap">
        <input type="hidden" name="category" value="${ __BOARD__.category }">
        <c:forEach var="faqVO" items="${__LIST__}">
            <div class="topic">
                <!-- 로그인 유/무 체크 체크박스 -->
                <c:if test="${not empty __AUTH__}">
                    <span class="article_chk" ><input type="checkbox" name="article_chk" value="${faqVO.seq}"></span>
                </c:if>
                <!-- 로그인 유/무 체크 끝 -->
                <div class="open">
                    <h2 class="question">
                        <span class="cate">[${faqVO.category}]</span> ${faqVO.title}
                    </h2>
                        <!-- 로그인 유/무 체크 수정버튼 -->
                        <c:if test="${not empty __AUTH__}">
                            <div class="modify">
                                <a href="/board/cs/faq/modify?currPage=${pageMaker.cri.currPage}&seq=${faqVO.seq}">수정</a>
                            </div>
                        </c:if>
                        <!-- 로그인 유/무 체크 끝 -->
                        <span class="faq-t"></span>
                </div>
                <!-- 생략 -->
            </div>
        </c:forEach>
    </div>

<!-- list.jsp 213번째 줄 -->
<c:if test="${not empty __AUTH__}">
    <div class="button_wrap">
        <ul class="button_box">
            <li><button type="button" id="regBtn">등록</button></li>
            <li><button type="button" id="removeBtn">삭제</button></li>
        </ul>
    </div>
</c:if>

``` 

</details>

### 📷 View
<details>
<summary>Image</summary>

![screencapture-localhost-8080-board-cs-faq-list-2023-11-16-11_56_27](https://github.com/sejungahn/seoulive/assets/80434780/00c77dfc-27b4-42a3-88fa-fc6b569893d3)

</details>
